# Home lab: Kali attacker and Ubuntu target on an isolated network

## Lab diagram

```
                         +------------+
                         |  Internet  |
                         +-----^------+
                               |  outbound only
                         +-----+--------+
                         | Home network |
                         +-----^--------+
                               |  outbound only (NAT through the Mac)
+------------------------------+---------------------------------+
| HOST: MacBook (macOS, UTM)                                     |
|                                                                |
|  Shared network (NAT), 192.168.64.0/24                         |
|  ============+================================  Mac: gateway   |
|              |                                                 |
|      +-------+---------+                                       |
|      | Kali (attacker) |   two network cards                   |
|      +-------+---------+                                       |
|              |                                                 |
|  Host-only network (lab), 192.168.128.0/24, no route out       |
|  ============+===================+============  Mac: also here |
|                                  |                             |
|                        +---------+--------+                    |
|                        | Ubuntu (target)  |   one network card |
|                        +------------------+                    |
+----------------------------------------------------------------+
```

Traffic:

- Kali to the internet and home network: allowed, outbound only. Nothing outside can start a connection to Kali.
- Kali and the target: both ways, over the lab network.
- The Mac and each guest: both ways.
- The target to the internet or home network: blocked. Nothing on the lab network forwards its traffic out.

## Machines

| | Attacker | Target |
|---|---|---|
| System | Kali Linux 2026.3 (rolling) | Ubuntu Server 26.04.1 LTS |
| Architecture | ARM64 (`aarch64`), virtualized | ARM64 (`aarch64`), virtualized |
| CPU cores | 4 | 2 |
| Memory | 8 GB | 2 GB |
| Disk | 64 GB | 20 GB |
| Interface | Desktop | Terminal only |
| Network card 1 | virtio-net-pci, Shared (NAT), 192.168.64.0/24 | virtio-net-pci, Host only (lab), 192.168.128.0/24 |
| Network card 2 | virtio-net-pci, Host only (lab), 192.168.128.0/24 | none |
| Hypervisor | UTM on an Apple Silicon Mac (QEMU backend) | same |

## Decisions and why

- **Attacker updates.** Kali reaches the internet for updates through its Shared card, which UTM connects through the Mac. The target, by contrast, must stay cut off from my home network and the internet: I will exploit vulnerabilities on it and run potentially malicious code, and that has to happen in a controlled, isolated environment.
- **Target updates.** After installing Ubuntu, I briefly connected it to the Shared network so it could fetch the latest updates and install the SSH server. Then I shut it down, switched its network card to Host only, took a snapshot and booted it again.
- **Clean state.** I took a snapshot of each machine after updating it and setting its network cards to their final modes, and I tested restoring from each one once. The snapshots are named `kali-2026.3-clean-2026-12-13` and `ubuntu-26.04.1-clean-ssh-2026-12-13`, so the machine, its state and the date are clear at a glance.
- **Clipboard.** Clipboard sharing is on between the Mac and the attacker, and off for the target, because a shared clipboard could be an escape route for malicious code I run on the target. The same holds for Kali: it is where I will run tools and exploits I do not fully trust, and anything on it could read what I copy on the Mac. So I turn Kali's clipboard sharing off before running those tests.
- **Shared folders.** Off for both guests, so no files are shared between the Mac and either VM. I will turn one on only if a specific test needs it.
- **Passwords.** Every account has its own password, stored in my password manager.

## What went wrong and how I found the cause

**No installer output.** After booting the installer images, I could get as far as the boot menu, but once I started the install both VMs showed only "Display output is not active". The cause: the boot menu draws on the virtual display, but once the Linux kernel takes over, on an ARM virtual machine it sends its console to a serial port, and I had not added one. I shut both machines down, added a serial device to each, rebooted, and finished both installations in the serial terminals.

**The attacker could not reach the target.** A ping from Kali to the target's lab address sent hundreds of packets and got no replies. Running `ip -brief address` on Kali showed only one network card, on the Shared range (192.168.64.0/24), while the target was on the lab range (192.168.128.0/24). The two machines were on different networks: Kali had no card on the lab network. I shut Kali down, added a second network card in Host only mode and rebooted, and the ping to the target got its replies.

## What this lab does not protect against

**A bug in the hypervisor or the host.** Everything inside the lab runs on my Mac through UTM, so the separation is only as strong as UTM and macOS. If either has an unknown flaw, one of my experiments could trigger it, and code could break out of a guest onto the host and from there reach my home network and the internet. The strongest fix would be separate physical machines on a private network with no internet connection at all, but at this stage that is too expensive. What I can do now is keep UTM and macOS updated: an escape would exploit a flaw in those, not in the guests, so their security fixes are what close known holes.

**Kali as a bridge.** Kali sits on both the lab network and the Shared network. If a compromised target attacked Kali over the lab network and won, it would gain Kali's access to my home network and the internet, with no software bug needed. To reduce this, I disconnect Kali's Shared card while attacking the target, so that during the riskiest work Kali has no route out either.
