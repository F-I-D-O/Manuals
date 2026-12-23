This manual is focused on [asymmetric encryption](https://en.wikipedia.org/wiki/Public-key_cryptography). As the principles are more or less the same for all technologies, we will focus on the technical aspects that differs.



# SSH

- [Home Page](https://www.openssh.org/)
- [Wiki](https://en.wikipedia.org/wiki/OpenSSH)
- [Official Manual](https://www.openssh.org/manual.html)

The SSH is a protocol for secure communication between two computers. There is a whole software suite around it, with programs for connecting, but also for generating keys and more.

The original ssh suite went proprietary (under the [SSH Communications Security](https://www.ssh.com/) Company), the free version, available on both Linux and Windows, is called OpenSSH. Everything we describe here refers to OpenSSH.


The basic usage is to connect to a remote computer:
```bash
ssh <username>@<address>
```

To close the connection, type `exit` to the console and press enter.

If we do not want to establish a connection, but just run a single command, we can add the command at the end of the ssh command:
```bash
ssh <username>@<address> <command>
```

By default, ssh use the key authentication if configuared, and resort to password authentication if not. If we want to force password authentication, we can use the `-o PreferredAuthentications=password` parameter.


## Authentication
There are two ways to authenticate to the server:

- password
- private key

Note that the server needs to be properly configured to accept your credentials. Specifically:

- for password authentication, the `PasswordAuthentication` option in `/etc/ssh/sshd_config` has to be set to `yes`. This is often disabled for security reasons.
- for private key authentication, the public key has to be added to your user account on the server. 

### Generating a key pair

- [Reference](https://man.openbsd.org/ssh-keygen)
- [Wiki](https://en.wikipedia.org/wiki/Ssh-keygen)

To generate a key pair, use the `ssh-keygen` command. Most important parameters are:

- `-f <filepath>`: specify the output file name for the generated key pair

During the key generation process, the command will prompt for a passphrase to protect the private key. An empty passphrase signalize no passphrase protection.

The program will generate two files:

- `<filepath>`: the private key file
- `<filepath>.pub`: the corresponding public key file


### Setting up the private key to be used for ssh connection
To use a private key for ssh connection, two conditions have to be met:

1. in Linux the private key has to have the right permissions:
	- the folder containing the key file has to be read/write/execute only for the owner (`700`)
		```bash
		install -d -m 700 ~/.ssh/private_keys
		```
	- the key file has to be read/write only for the owner (`600`)
		```bash
		install -m 600 <private key file> ~/.ssh/private_keys/
		```

1. you have to specify that the private key should be used for the connection. This can be done in multiple ways:
    - using the `-i` parameter of the `ssh` command
    - specifying the key in the `~/.ssh/config` file
    - using ssh agent (see the SSH Agent section below)
    - selecting the key in an application with GUI


### Authentication Troubleshooting

**If the server does not respond:**

1. check the ssh status with: `service ssh status`
2. check the ssh port with `sudo netstat -tpln`

**If the key is not accepted:**
Check the log file: `sudo tail -c 5000 /var/log/auth.log`

## SSH Tunneling
An SSH tunnel can be created by the `ssh` command. The usuall syntax is following:
```bash
ssh -L <local port>:<remote machine>:<remote port> <ssh server username>@<ssh server address>
```

The `-L` argument stands for *local port forwarding*, i.e., we forward a local port to some remote port.

Example:
```bash
ssh -L 1111:localhost:5432 fiedler@its.fel.cvut.cz
```
The *local port* (here `1111`) is arbitrary, we can use any free port. The aplications using the tunnel should then be configured as:

- host=`localhost`
- port:=`1111`

The *remote machine* is the address of the machine we want to access relative to the *ssh server*. If the ssh server is running on the computer we want to access through the tunnel, we can use `localhost`. Analogously, the *remote port* is the port we wan to use on the remote machine (here `5432` is a PostgreSQL db port).

The `ssh server username` and `ssh server address` are then the username/address of the remote machine. On top of that, we need  password or priveta key to validate our identity. Note that the credential here are the credential for the server, not the credentials of the service we are accessing through the ssh connection. Those credentials has to be usually supplied by the application accessing the service through the ssh tunnel.

The connection can be canceled any time byping `exit` to the console.

[More information](https://linuxize.com/post/how-to-setup-ssh-tunneling/)

### Tunnel Troubleshooting
This guide suppose that the tunnel creation command run without any error message. If there is an error during the tunnel creation, check the [Authentication Troubleshooting](#authentication-troubleshooting) section.

#### `channel 3: open failed: connect failed: Name or service not known`
This error means that the ssh server cannot find the server specified as the tunnel destination. Check the tunnel destination address and port for typos.


#### General Tools

1. If the tunnel seems to not work, first use a command line tool to be sure:
	- web browser for HTTP tunnels (remote port 80)
	- `psql` for postgeSQL tunnels (remote port 5432)
	- `telnet` for telnet tunnels (reote port 23)
2. If the test is unsucessful, try to kill all ssh connections to the server by shutting down all applications with ssh connections tunnels, untill there will be only one connection at the server (the console). The number of ssh connections can be checked with: `sudo netstat -nap | grep :22`


## Configuration

There are two things to configure for SSH.

- SSH client: the app that helps us to connect to SSH servers.
- SSH server (daemon): the app that allows other machines to connect via SSH.

Both are configured using a plaintext format with a `conf` file extension. Each option is in the form of:

```conf
<option> <value>
```

You can either edit the config file directly, or you may use the Linux way of adding a configuration snippet in the `.d` directory. The files are in:

- SSH client: `/etc/ssh/ssh_config` and `/etc/ssh/ssh_config.d/`
- SSH server: `/etc/ssh/sshd_config` and `/etc/ssh/sshd_config.d/`


### Configuring SSH Access on Server
To enable SSH access, follow these steps:

1. Install openssh server
	- Ubuntu: `sudo apt update && sudo apt install openssh-server`
	- Windows: `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`
2. Configure access
	- Password authentication (enabled by default)
		- to disable, use `PasswordAuthentication no`
	- [Key authentication](#enabling-key-authentication-for-a-user)
3. Restart the ssh server:
	- Ubuntu: `sudo service ssh restart`
	- Windows: `Restart-Service sshd`


#### Enabling key authentication for a user
The user can only use a private key for authentication if the corresponding public key is assigned to the user on server. This is done by adding the public key to the `/home/<username>/.ssh/authorized_keys` file. For a fresh user with no keys, this can be easily established with the following two commands:
```bash
install -d -m 700 -o <username> -g <username> /home/<username>/.ssh
echo '<public key content>' | install -o <username> -g <username> -m 644 /dev/stdin /home/<username>/.ssh/authorized_keys
```

Note the **permissions** in the above commands:

- `700` for the `.ssh` directory, which is read/write/execute only for the owner
- `644` for the `authorized_keys` file, which is read/write only for the owner, and read only for the group and others.

The format of the file is simple: each line contains one public key. Empty lines, or lines starting with `#` are ignored. The public key is specified in the same format as in the public key file (`<key name>.pub`).

#### Restricting access to a specific command
With the `authorized_keys` file, we can also restrict the user by wrapping the commands he can execute with our own script. This restriction applies to a specific key. We configure the wrapping command by adding the following to the beginning of the key line:
```
command="<path to the command>" ssh-rsa AAAA...
```


### WSL configuration

1. port `22` can be used on Windows, so change the port to `2222`
2. when loging from Windows use `127.0.0.1` as a host

To change the port:

- on older systems:
	- change the port in the `/etc/ssh/sshd_config` file
	- restart the ssh server: `sudo service ssh restart`
- on newer systems:
	1. `mkdir /etc/systemd/system/ssh.socket.d`
	2. `vim /etc/systemd/system/ssh.socket.d/<some name>.conf`
	3. add the following content:
		```conf
		[Socket]
		ListenStream=
		ListenStream=2222
		```
	4. `systemctl daemon-reload`
	5. `systemctl restart ssh.socket`


## SSH Agent
Normally, the SSH client process runs only while the SSH session is active, then, it is terminated. That means that we have to reenter the passphrase for the private key every time we want to connect to the server. To overcome this limitation, we can use the an SSH agent program.

An SSH agent is a process for storing decrypted SSH keys in memory. This means that we have to enter the passphrase only once per each OS login. The agent can be configured to automatically run on OS startup. The default SSH agent is `ssh-agent`, the rest of the section is dedicated to this agent.

To successfully use the agent, we need to:

1.  start the agent, either manually or automatically on OS startup
2.  add the keys to the agent (only once)

### Starting the agent
The starting of the agent is different for each OS:

- **Linux**: the agent can be started manually by running:
	```bash
	eval `ssh-agent`
	```
	We need to evaluate this command as it sets some environment variables. As the process cannot set the environment variables of the parent process due to security reasons, the `ssh-agent` prints the necessary commands to the console. By using eval, the `ssh-agent` is executed first, it prints the environment setup commands to stdout, which is captured by the eval command and executed.
- **Windows**: we need to start the OpenSSH agent service. Consult the [Windows Manual](<Windows/Windows Manual.md#ssh-key-agent>) for more details.

### Listing keys
To list the keys stored in the agent, run:
```bash
ssh-add -l
```

### Adding keys
To add a key to the agent, run:
```bash
ssh-add <path to key>
```

### Debuging
If the agent is running and the key is listed, the first thing to try is to connect via ssh to see whether it is an agent/ssh issue or an issue of the program using the SSH (like git, IDE, file manager...)



## `known_hosts` file
To know that a connection leads to the desired server and not to some impersonator, the server sends its public key to the client. The client then checks the public key against the list of keys previously set as valid. This list is stored in the `.ssh/known_hosts` file. The format of the file is:
```
<server address> <key type> <key>
```
Each line contains one server record. What is confusing here is that each server can have multiple records, due to:

- different key type (e.g., RSA, ECDSA)
- key for both host name and IP address (e.g., `github.com` and `140.82.121.3`)
It is important to delete/updete all of these recorsds in case the server change its keys.

More info is at this [SO answer](https://security.stackexchange.com/questions/20706/what-is-the-difference-between-authorized-keys-and-known-hosts-file-for-ssh/20710#20710).


## SCP: Copying files over SSH
[Reference](https://man.openbsd.org/scp.1)

The `scp` command is used to copy files over SSH. The syntax is:
```bash
scp <source> <destination>
```
The `<source>` and `<destination>` can be either local or remote. The remote files are specified using the `<username>@<address>:<path>` syntax.

Note that only basic file copying is supported with `scp`. Things like **smart overwriting based on file modification times or checksums are not supported**.

### Troubleshooting

- `protocol error: filename does not match request`: This error is triggered if the path contains unexpected characters. Sometimes, it can be triggered even for correct path, if the local console does not match the remote console. In that case, the solution is to use the `-T` parameter to disable the security check.
- `file does not exists`: This can happen if the path is incorrect, but also if we use some bad quotting. If the solution is not obvious, try the most simple path possible in command line.


## List all active connections on a server
To list all active connections on a server, we can use the `lsof` command and filter the output for the ssh connections:
```bash
lsof -i -n | grep ssh
```



# Virtual Private Network (VPN)
[wiki](https://en.wikipedia.org/wiki/Virtual_private_network)

Virtual Private Network is a network

- that is established over the internet, ignoring the real network topology (i.e., *virtual*)
- you can operate securely, shielded against actors outside the network (i.e., *private*)

We can divide VPN by the provider type:

- **Commercial**: the provider is a company that offers a VPN service.
- **Institutional**: the provider is a company or organization that offers a VPN to its employees/members.
- **Self-hosted**: we run the VPN ourselves.
	- [WireGuard](https://www.wireguard.com/) 
	- [Tailscale](https://tailscale.com/) ([Wiki](https://en.wikipedia.org/wiki/Tailscale)): wrapper around WireGuard, makes it easier to use

## WireGuard
[WireGuard](https://www.wireguard.com/)

WireGuard is a modern VPN protocol. Similarly to SSH, it is based on a public key exchange between the peers to establish secure communication channels, while the private keys never leave the peers.

Typical setup on each peer:

1. generate the private key and the corresponding public key
	```bash
	wg genkey | tee privatekey | wg pubkey > publickey
	```
1. create the WireGuard configuration file in `/etc/wireguard/<interface>.conf`, where `<interface>` is the name of the network interface, e.g., `wg0`. Typical content of the configuration file:
	```ini
	[Interface]
	PrivateKey = <contents of privatekey>
	Address = <IP address of this peer>

	[Peer]
	PublicKey = <public key of the other peer>
	Endpoint = <IP address and port of the other peer>
	AllowedIPs = <IP addresses allowed through the VPN>
	```
1. start the WireGuard interface
	```bash
	sudo wg-quick up <interface> # or equivalently using systemctl
	systemctl enable --now wg-quick@<interface>
	```



# GNU Privacy Guard (GPG)
[GPG](https://en.wikipedia.org/wiki/GNU_Privacy_Guard) is a second most popular tool for encryption, after the SSH keys. Apart from encryption capabilities, it offers also a management of subkeys, and a possibility to revoke the key. It can be downloaded from the [GNU-PG website](https://gnupg.org/download/).

GPG comes with a build in key agent. 

To **list** the keys added to the agent, use `gpg --list-keys`. 

To **import** a key, call `gpg --import <keyfile>`.


## Key expiration
There is a mechanism for key expiration in GPG. However, it is important to understand that the expiration date is mostly not a security feature! It can be useful in the following cases:

- you lose access to the key, and nobody else can access it as well. In that case, you cannot revoke the key, but you can just wait until the key expires.
- you set the expiration date for subkeys. For subkeys, the expiration date is a security feature, as it cannot be changed without the main key.

To prolong the expiration date, we can use the `gpg --edit-key <key-id>` command. After using it:

1. choose the key you want to edit by number
1. now the chosen key should be marked with an asterisk `*`. Enter `expire` 
1. choose the new expiration date
1. save the changes by `save`


## Troubleshooting

### `partial length invalid for packet type 63`
This can happen if the private key has a wrong encoding. It can be fixed by cnverting the key file to ASCII encoding.


# Storing passwords for the command line tools
Sometimes, we need to store passwords for the command line tools on the local machine. For non-sensitive passwords, we can just store them in a file that is not versioned. However, for sensitive passwords and authentication tokens, we should not store them in plain text. We have two options:

- Use a Credential Manager, or
- Encrypt the file where the passwords are stored.

## Credential Managers
There are plenty of credential managers available for each OS. If we want to avoid the differences between the OS, we can use the python [keyring](https://pypi.org/project/keyring/) package.

## Python keyring
[homepage](https://pypi.org/project/keyring/)

The keyring package is a Python library that provides a way to store passwords in a secure way. It uses a system-specific backend to store the passwords. 

To manage the passwords, we can use the `keyring` command provided by the package. The basic usage is:
```bash
keyring set <service> <username> # set the password. After running this command, the password is prompted
keyring get <service> <username> # get the password
```

To use the keyring in a Python script, we use the `keyring` package:
```python
import keyring

password = keyring.get_password("service", "username")
```


# WebAuth (passkeys)
[WebAuthn](https://en.wikipedia.org/wiki/WebAuthn) is a standard for passwordless authentication using a hardware key. It is a successor of the multifactor authentication. 

The multifactor authentication typically consists of:

- a password, supplied by the user
- authentication by an external device, typically a smartphone

Contrary to that, WebAuthn does not require a password, but only a hardware key. Typically, the key is a smart phone, tablet or a laptop. The hardware key validates the user's identity either by a PIN code or by a biometric factor.

Web auth has two modes:

- **Multi-factor mode**: works like the traditional multifactor authentication: a password is supplied first and then only a confirmation (e.g., hitting enter) is required on the hardware key.
- **Single-factor mode**: only the hardware key is required, but user verification is required with the hardware key (e.g., a PIN code or a biometric).



# Microsoft Login
Together with its products, Microsoft pushes a centralized login system. As the system is far from intuitive, we will cover it here.

The main login page is https://login.microsoftonline.com. At this page all logged accounts can be seen. Also, we can log in here to a new account. This is very important as Microsoft login system has a design flaw that sometimes cause a redirection to an incorrect login page, if the user uses multiple accounts on the same device. When we use the login.microsoftonline.com page, we bypass this malfunctioning login system and we can choose the correct account manually.


# LastPass

## Multiple passwords for the same domain
Sometimes, only the subdomain differs between sites with different authentication. If that is the case, the solution is to add an URL rule for that domain:

1. go to `Advenced options` -> `Autofill Settings` -> `URL Rules`
1. Add a new rule with the following parameters:
	- `URL`: the domain name, e.g., `example.com`
	- check the `Host matching` checkbox