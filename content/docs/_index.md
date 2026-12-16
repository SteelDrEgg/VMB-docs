---
title: Documentation
linkTitle: Docs
description: "Complete VrMocapBox (VMB) documentation: installation, core concepts, the various inputs and outputs, cross-machine routing, command line, and the VMB protocol."
weight: 1
type: docs
icon: fa-solid fa-book
sidebar_root_for: self
toc_root: true
no_list: true
---

VrMocapBox (VMB) is a relay hub for motion capture and face tracking data: it collects data from various tracking software and devices, combines it according to the routing you configure, and distributes it to the receivers you choose.

{{< cards >}}
{{< card title="VMB" link="/docs/vmb/" icon="fa-solid fa-cube" >}}
Installation, core concepts, data types, routing, interface, cross-machine forwarding, command line, and the VMB protocol.
{{< /card >}}
{{< card title="Inputs" link="/docs/inputs/" icon="fa-solid fa-right-to-bracket" >}}
All data sources that can feed into VMB, one page per input.
{{< /card >}}
{{< card title="Outputs" link="/docs/outputs/" icon="fa-solid fa-right-from-bracket" >}}
All targets VMB can send to, one page per output.
{{< /card >}}
{{< card title="Integrations" link="/docs/integrations/" icon="fa-solid fa-puzzle-piece" >}}
Unity and Warudo plugins for use with VMB.
{{< /card >}}
{{< /cards >}}

For first-time use, read [Installation]({{< relref "/docs/vmb/install" >}}) and [Core concepts]({{< relref "/docs/vmb/concepts" >}}) first.
