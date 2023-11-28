This page shows how to configure OpenSSH server and connect from PC.

## Use OpenSSH in your Raspberry Pi

SSH is one way of accessing from remote to Raspberry Pi.
Buildroot provides OpenSSH package (server/client), so you can easily configure them.

## 1. Add OpenSSH package

Enable `openssh` (and `client`, `server` if needed) at *Target packages* > *Networking applications*.

<img width="720" src="https://github.com/Enchan1207/rpi-buildroot/assets/51850597/3a7ffae7-4778-4a9b-964d-961a3fbac9ee">


## 2. SSH configuration

There are two types of SSH authentication: password and public key.

> [!WARNING]
> This page shows how to login **as root** from remote. It'll become security risk. Suggested way is create general user and configure ssh for it. (There is no page about it in this wiki yet.)

### 2.1. Authentication preparation

#### When using password authentication:

> [!WARNING]
> Password authentication is easy, **but dangerous**. Even more so if you want to expose the port to internet.

Set root password at *System configuration*.

<img width="720" src="https://github.com/Enchan1207/rpi-buildroot/assets/51850597/ae89425f-907c-438c-a113-c78865956530">

#### When using publickey authentication:

First, generate key-pair using `ssh-keygen`.

```sh
ssh-keygen -t ed25519
```

and inject generated public key into `/root/.ssh/authorized_keys` using [RootFS overlay](./RootFS_overlay).

### 2.2. Configuration injection

Add `sshd_config` (at `/etc/ssh/`) using [RootFS overlay](./RootFS_overlay).

In this page, set `PermitRootLogin yes`. Again, this is **unsafe**. If you want to use password authentication, also set `PasswordAuthentication yes` (`PubkeyAuthentication` is often already enabled).

## Notes

Regardless authentication ways, "Host key verification" may fail.
SSH uses "server fingerprint" to verify destination server. This parameter will be changed each time the image is built.

Easy solution is to remove public key of ex-server from `known_hosts` file. And I also do it, but I think there is more right way...
