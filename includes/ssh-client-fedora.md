<!-- 
Copyright (c) 2026 Benjamin Haube
SPDX-License-Identifier: ISC
-->

### :symbols-square-terminal:&ensp;SSH Client

#### Bitwarden Key Agent

Bitwarden is utilized to securely store SSH keys. To enable the agent you need to install the Bitwarden desktop application and edit the `.bashrc` file. See ["Bitwarden SSH Key Agent"](../03_services/ssh.md#bitwarden-ssh-key-agent) for documentation.

#### Config File

Key-based authentication is enabled for [SSH](../03_services/ssh.md#credentials) sessions on all servers on the network, and password authentication is disabled. To avoid getting the error, `too many authentication attempts`, when attempting to log in; the servers need to be added to a configuration file in the `~/.ssh` directory. See ["SSH Config File"](../03_services/ssh.md#ssh-config-file_1) for documentation.  
