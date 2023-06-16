Google Cloud servers have a default configuration that is incompatible with Guacamole proxying SSH connections. To rectify this, perform the following configuration changes. These instructions are written for Ubuntu servers but may work for other Linux distributions.

1. Create the new user add them to the wheel group.
```
sudo useradd <newuser>
sudo usermod -aG sudo <username>
```

2. Edit the SSH configuration file `/etc/ssh/sshd_config`. Ensure the PasswordOnly setting is set to yes and add RSA to the HostKeyAlgorithm
```
PasswordAuthentication yes
...
HostKeyAlgorithms +ssh-rsa
```

