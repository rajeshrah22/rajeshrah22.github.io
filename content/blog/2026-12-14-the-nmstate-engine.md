+++
title = "The NMstate Engine"
date = 2026-12-01
description = "The core logic of nmstate, a declarative network config tool for Linux"
[taxonomies]
tags = ["linux", "nmstate", "networking", "Rust"]
+++

When a machine boots, the network may have to come up before anything can. In certain OpenShift installers,
nmstate config is along this boot path, and if the config goes wrong, the boot fails.
In the past year or 2, the nmstate network configuration tool has stabilized into what it is today.
Meaning it works, people use it, and no major refactors are planned. Now is the time to actually read
through the code, master it, with the goal of maintaining it and not letting the ship sink.
What does the user desired config experience as it goes through the processing pipeline of nmstate?
We will follow the journey of the config through the NetworkManager backend in the `query_apply` path.

So, what will this YAML experience as it goes through nmstate?

```yaml
interfaces:
- name: br1
  type: linux-bridge
  state: up
  bridge:
    port:
    - name: eth1
    - name: eth2
- name: eth1
  state: up
  type: ethernet
  ipv4:
    enabled: true
    dhcp: false
    address:
    - ip: 168.144.122.4
      prefix-length: 24
- name: eth2
  state: up
  type: ethernet
  ipv4:
    enabled: true
    dhcp: false
    address:
    - ip: 192.168.122.2
      prefix-length: 24
```

In this example, we have a linux-bridge, and 2 ethernet interfaces with
static IP config. The slight complexity here comes when you have a controller
interface (br1) that controls port interfaces (eth1 and eth2). This will
exercise a particularily interesting part of the nmstate engine.

## The Pipeline

NMstate is a one-shot application that takes in a YAML on the frontend and applies it into
NetworkManager connection profiles on the backend -- without a persistent daemon like process.
It roughly follows the sequence below:

1. Deserialize desired YAML.
2. Fill in ommited info in desired state with current state (MergedNetworkState).
3. Writes to NetworkManager connection profiles and activates / reapplies them.
4. Goes into a verification loop: wait for NetworkManager to configure the networking
   correctly by querying current information from the kernel.

The goal of this sequence is to translate the user requested state into the NetworkManager
representation and verify that it indeed was applied properly. We will see how each stage
shapes our desired YAML state show in the previous section.

Let's now start the journey.

## Start of the journey: Public API

We will go into how that YAML will be deserialized into a Rust representation. Going from top
to bottom. First, the top level struct:

```rust
// stripped down for blog
pub struct NetworkState {
    pub rules: RouteRules,
    pub routes: Routes,
    pub interfaces: Interfaces,
}
```

`NetworkState` struct in `rust/src/lib/net_state.rs` is the top level public struct. This is what the desired YAML will
be deserialized into. We only have interfaces in this example, so we will mainly be focused on the list of interfaces
that is part of the desired network state. Here, is where the first distinction between interface types occur
The class of interfaces represented with a kernel netdev is called `kernel_ifaces` and the class of interfaces that are
represented in userpsace daemons such as OVS bridges and IPsec interfaces are called `user_ifaces`. Both our interface
types linux-bridge and ethernet are kernel interface types (See `man ip-link`).

See more aboute Rust data type serialization / deserialization in the `serde_rs` docs [2].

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
    Dummy(Box<DummyInterface>),
    Ethernet(Box<EthernetInterface>),
    LinuxBridge(Box<LinuxBridgeInterface>),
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

So what are these? This is the main mechanism to enable partial applies.

For example:
```yaml
# insert example here
```

MergedInterfaces processing is arguably the most complicated part of the
codebase.

### MergedInterfaces

### MergedInterface

### Desired state pre-processing

### Smart Processing

There are many such smart processing function that are done in `MergedInterfaces::process()`
which is arguably one of the most complicated parts of the codebase. Implicitly, some
of these steps depend on some previous steps.
