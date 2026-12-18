+++
title = "The NMstate Engine"
date = 2026-12-01
description = "The core logic of nmstate, a declarative network config tool for Linux"
[taxonomies]
tags = ["linux", "nmstate", "networking", "Rust"]
+++

In the past year or 2, the nmstate core library has stabilized into what it is today. Meaning
it works, people use it, and no major refactors are planned. Now is the time to actually read
through the code, master it, with the goal of maintaining it and not letting the ship sink.

What does the user YAML experience as it goes through the processing pipeline of nmstate?
In this blog, we will lay out the core logic of nmstate in the `query_apply` mode. We will
also focus on the NetworkManager backend since this is what most of our users care about.

In the end, you may realize that the essence of this project is quite simple. However,
it is critical to understand as it is used in boot path and network configuration operators
in Openshift.

## The Pipeline

NMstate is a one-shot application that takes in a YAML on the frontend and applies it into
NetworkManager connection profiles on the backend -- without a persistent process like a
daemon. It roughly follows the below sequence:

1. Deserialize desired YAML.
2. Fill in ommited info in desired state with current state (MergedNetworkState).
3. Writes to NetworkManager connection profiles and activates / reapplies them.
4. Goes into a verification loop: wait for NetworkManager to configure the networking
   correctly by querying current information from the kernel.

## Start of the journey: CLI and Public API

### The CLI

The cli code lives in `rust/src/cli/`. There is a main entry point file called `ncl.rs` where
a cargo-clap application is built to parse commandline arguments:

```rust
let mut app = clap::Command::new(APP_NAME)
    .version(clap::crate_version!())
    .author("Gris Ge <fge@redhat.com>")
    .about("Command line of nmstate")
    .subcommand_required(true)
```

Each subcommand is added onto with a builder pattern chain. Here is a simplified snippet:
```rust
.subcommand(
    clap::Command::new("show")
        .about("Show network state")
        .alias("s")
        .arg(
            clap::Arg::new("IFNAME")
                .index(1)
                .help("Show specific interface only"),
        )
)
```

## The NetworkState API

`NetworkState` struct in `rust/src/lib/net_state.rs` is the top level public struct. This is what the desired YAML will
be deserialized into. Below is the stripped down version of the rust struct:

```rust
pub struct NetworkState {
    pub rules: RouteRules,
    pub routes: Routes,
    pub interfaces: Interfaces,

    // Apply options
    pub(crate) kernel_only: bool,
    pub(crate) no_verify: bool,
    pub(crate) no_commit: bool,
    pub(crate) timeout: Option<u32>,
    pub(crate) include_secrets: bool,
    pub(crate) include_status_data: bool,
    pub(crate) running_config_only: bool,
    pub(crate) memory_only: bool,
    pub(crate) override_iface: bool,
}
```

This is the simplest way to consume this NetworkState API:
```rust
use nmstate::NetworkState;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // 1. Define the desired state as YAML
    let yaml_state = r#"
interfaces:
  - name: eth1
    type: ethernet
    state: up
"#;

    // 2. Deserialize into NetworkState
    let net_state: NetworkState = serde_yaml::from_str(yaml_state)?;

    // 3. Apply the state (synchronously)
    net_state.apply()?;

    Ok(())
}
```

The `serde_yaml` rust crate provides convenient serialization and deserialization
between YAML and rust data structures. You can read more thoughts about the YAML
schema in my previous blog here. <!-- Insert link here to previous blog -->

## Interface types

Top level interface enum exists in `rust/src/iface.rs`.

Each Interface is represented as a tagged union with Rust.
To access the interface details, you are first forced to recognize
the type of the interface by unwrapping the Rust enum. Then you
can access the underlying data which exists in one of the files
in `rust/src/lib/ifaces/<type>.rs`.

```
/// Represent a kernel or user space network interface.
pub enum Interface {
    Bond(Box<BondInterface>),
    Dummy(Box<DummyInterface>),
    Ethernet(Box<EthernetInterface>),
...
    MacVlan(Box<MacVlanInterface>),
    MacVtap(Box<MacVtapInterface>),
    Vrf(Box<VrfInterface>),
...
}
```

Every interface type contains some base information, which is stored in the
base field pointing to a `BaseInterface` struct. This is the composition
paradigm of sharing core data with bunch of other data types, in place
of inheritance, which other languages use.

```rust
pub struct EthernetInterface {
    pub base: BaseInterface,
    pub ethernet: Option<EthernetConfig>,
    pub veth: Option<VethConfig>,
}
```

## Core Internal Logic and Data Structures

### Merged* Network Representations

So what are these? This is the main mechanism to enable partial applies.

For example:
```yaml
# insert example here
```

MergedInterfaces processing is arguably the most complicated part of the

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
pub(crate) struct MergedInterface {
    // used for verification: clone of desired
    // that may be modified for verification.
    pub(crate) for_verify: Option<Interface>,
    // used for applying on backend: clone of desired
    // that may be modified for application.
    pub(crate) for_apply: Option<Interface>,
    // merge of current and desired
    pub(crate) merged: Interface,
    // unmodified copy of the desired state
    // straight from the YAML.
    pub(crate) desired: Option<Interface>,
    pub(crate) current: Option<Interface>,
}
```

### MergedInterfaces
```rust
pub(crate) struct MergedInterfaces {
    pub(crate) kernel_ifaces: HashMap<String, MergedInterface>,
    pub(crate) user_ifaces: HashMap<(String, InterfaceType), MergedInterface>,
    pub(crate) insert_order: Vec<(String, InterfaceType)>,
    pub(crate) ignored_ifaces: Vec<(String, InterfaceType)>,
    pub(crate) sriov_vf_references: HashSet<SrIovVfRef>,
    pub(crate) memory_only: bool,
    pub(crate) mode: NetworkStateMode,
    pub(crate) iface_name_search: InterfaceNameSearch,
}
```

### MergedInterface
```rust
pub(crate) struct MergedInterface {
    pub(crate) for_verify: Option<Interface>,
    pub(crate) for_apply: Option<Interface>,
    pub(crate) merged: Interface,
    pub(crate) desired: Option<Interface>,
    pub(crate) current: Option<Interface>,
}
```

### Desired state pre-processing

### Smart Processing

There are many such smart processing function that are done in `MergedInterfaces::process()`
which is arguably one of the most complicated parts of the codebase. Implicitly, some
of these steps depend on some previous steps.

```rust
// Contains all the smart modifications, validations among interfaces
fn process(&mut self) -> Result<(), NmstateError> {
    // Must run before the allow-extra-ports processing, which removes
    // from the current state any port missing in the desired port list.
    self.ensure_ovs_local_port()?;
    self.process_allow_extra_ovs_patch_ports_for_apply();
    self.process_allow_extra_bridge_ports_for_apply();
    self.apply_copy_mac_from()?;
    self.validate_hsr_mac()?;
    self.copy_hsr_mac()?;
    self.validate_controller_and_port_list_confliction()?;
    self.resolve_port_name_ref()?;
    self.resolve_parent_name_ref()?;
    self.handle_changed_ports()?;
    self.resolve_port_iface_controller_type()?;
    self._set_up_priority()?;
    self.check_overbook_ports()?;
    self.check_infiniband_as_ports()?;
    self.mark_orphan_interface_as_absent()?;
    self.process_veth_peer_changes()?;
    self.validate_dispatch_script_has_no_checkpoint()?;
    self.validate_alt_names()?;
    let gen_conf_mode = self.mode == NetworkStateMode::GenerateConfig;
    for iface in self
        .kernel_ifaces
        .values_mut()
        .chain(self.user_ifaces.values_mut())
        .filter(|i| i.is_changed())
    {
        iface.post_inter_ifaces_process(gen_conf_mode)?;
    }
    Ok(())
}
```

### Controller port abstraction



## Nispor Query and apply

Queries the current state and then
translates nispor structures into the
nmstate structures.

## NetworkManager backend

Managed connections.
