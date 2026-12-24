+++
title = "Shoof"
description = "A native Linux desktop frontend for OpenSnitch."
template = "project"

[extra]
id = "shoof"
+++

Shoof is a Qt 6 app for reviewing outbound network activity, responding to connection prompts and managing supported firewall rules. The OpenSnitch daemon stores and enforces the rules.

- Group connections by app or destination and inspect the latest event for each group
- Allow or deny connections with a chosen rule scope and duration
- Inspect matching conditions and enable or disable supported rules
- View live bandwidth and recent destinations on an offline map

Packages are available for Ubuntu 24.04 and Fedora 44 on x64. See the [installation guide](https://github.com/MohamedElashri/shoof#install) for supported OpenSnitch versions and the setup helper for your distribution.
