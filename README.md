# Lab 2 — Linux Server Security

## Overview

This lab focuses on securing an Amazon Linux 2023 server
hosted on AWS Lightsail through user management, SSH key
authentication, firewall configuration, and network verification.

## Environment

- Amazon Linux 2023
- AWS Lightsail
- macOS Terminal
- OpenSSH
- Nmap

## Objectives

- Create a user with sudo privileges.
- Configure SSH key authentication.
- Disable SSH password authentication.
- Restrict inbound traffic to ports 22, 80, and 443.
- Verify access restrictions using Nmap.

## 1. User Creation and Sudo Access

Created a new user named `devops` and added it to the
`wheel` group. Verified administrative privileges using
the `id` and `sudo whoami` commands.

**Result:** Sudo access was successfully verified.

![User and Sudo Verification](s1.png)

## 2. SSH Key Ownership and Permissions

Generated an Ed25519 SSH key pair and configured the
public key in the user's `authorized_keys` file.

Applied the following permissions:

| File or Directory | Permission |
|---|---|
| `.ssh` | 700 |
| `authorized_keys` | 600 |

![SSH Permissions](s2.png)

## 3. SSH Key Authentication

Connected to the server using a private SSH key protected
by a passphrase.

SSH key authentication removes the need to use the Linux
user password for remote SSH login.

![SSH Key Authentication Prompt](ss2.png)

## 4. SSH Configuration Validation

Validated the SSH configuration and verified the
effective authentication settings.

| Setting | Value |
|---|---|
| Public Key Authentication | Enabled |
| Password Authentication | Disabled |
| Keyboard Interactive Authentication | Disabled |

![SSH Configuration](s3.png)

## 5. Password Authentication Test

Attempted to connect to the server with public key
authentication disabled.

**Result:** Permission denied, confirming that password
authentication was refused.

![Password Login Denied](s4.png)

## 6. AWS Firewall Configuration

Configured AWS Lightsail IPv4 firewall rules to restrict
inbound traffic to the required TCP ports.

| Port | Service |
|---|---|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |

Access was restricted to a specific public IP address,
with Lightsail browser SSH also permitted.

![Firewall Rules](ss1.png)

## 7. Network Port Verification

Used Nmap to verify the status of the configured ports.

| Port | Service | Status |
|---|---|---|
| 22 | SSH | Open |
| 80 | HTTP | Open |
| 443 | HTTPS | Closed |

Port 443 is allowed by the firewall, but no HTTPS
service was confirmed to be listening on it.

![Port Scan Results](s5.png)

## Troubleshooting

During the lab, I resolved several issues related to:

- User creation and group membership.
- SSH key ownership and file permissions.
- Connecting through the correct server IP address.
- Installing and using Nmap.
- Understanding the difference between an SSH
  passphrase and a Linux user password.

## Results

- [x] Created a user with sudo privileges.
- [x] Configured SSH key authentication.
- [x] Verified that password login is refused.
- [x] Restricted IPv4 firewall access to the required ports.
- [x] Verified the status of ports 22, 80, and 443.
- [ ] Completed a full TCP port scan.

## Conclusion

This lab provided practical experience in Linux user
administration, SSH security, firewall configuration,
network verification, and troubleshooting.
