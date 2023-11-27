This page shows how to configure OpenSSH server and connect from PC.

## Use OpenSSH in your Raspberry Pi

SSH is one way of accessing from remote to Raspberry Pi.
Buildroot provides OpenSSH package (server/client), so you can easily configure them.

### 1. Add OpenSSH package

Enable `openssh` (and `client`, `server` if needed) at *Target packages* > *Networking applications*.

<img width="720" alt="openssh_package" src="https://github.com/Enchan1207/rpi-buildroot/assets/51850597/3a7ffae7-4778-4a9b-964d-961a3fbac9ee">


### 2. SSH configuration

There are two types of SSH authentication: password and public key.
Password authentication is easy, but dangerous. Even more so if you want to expose the port to internet. So, at this page, I'll explain both methods.

#### Use password authentication

...

#### Use publickey authentication

...

## Notes

Regardless authentication ways, "Host key verification" may fail.
SSH uses "server fingerprint" to verify destination server. This parameter will be changed each time the image is built.

Easy solution is to remove public key of ex-server from `known_hosts` file. And I also do it, but I think there is more right way...
