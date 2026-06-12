# Linux Privilege Escalation Attack Simulation

## Project Overview
This section documents a practical simulation of a Linux Privilege Escalation attack. Privilege escalation involves exploiting software bugs, design flaws, configuration errors, or weak security controls within an operating system to elevate a low-privileged user account to administrative (root) access. 

The primary focus of this exercise is **vertical escalation**, demonstrating how an attacker moves from a highly restricted user shell to full administrative control over the target environment.

---

## Attack Blueprint and Specifications

### System Configurations
The simulation was executed within an isolated local network using the following infrastructure:

* **Attack Machine:**
  * **Operating System:** Kali Linux
  * **IP Address:** 192.168.1.6
  * **Core Tools utilized:** `searchsploit`, `python3` (HTTP server module)

* **Target Machine:**
  * **Operating System:** Metasploitable2 (Vulnerable-by-design Linux distribution)
  * **IP Address:** 192.168.1.5

### Common Escalation Vectors Reviewed
* **Kernel Exploits:** Exploiting known vulnerabilities in unpatched or outdated Linux kernels.
* **Misconfigured Sudo/SUID:** Leveraging improperly restricted Sudo permissions or binaries with the SetUID (SUID) flag enabled.
* **Credential Harvesting:** Locating exposed passwords, private keys, or configuration files to hijack higher-privileged accounts.

---

## Methodology and Execution Steps

### Phase 1: System Information Gathering
Upon gaining initial access as a low-privileged user, the following enumeration commands were executed to map out the system's security posture and identify escalation pathways:

* `whoami`: Confirms the current active username operating within the session.
* `id`: Prints the real and effective user ID (UID) and group ID (GID) details to verify privilege constraints.
* `hostname`: Identifies the system network name.
* `sudo -l`: Lists the specific commands the current low-privileged user is authorized to execute via `sudo`, revealing potential misconfigurations.

### Phase 2: Vulnerability Exploitation via Misconfigured Sudo
During enumeration, it was discovered that the low-privileged user had rights to run the `find` binary via `sudo` without password authentication. 

To exfiltrate the initial environment or host exploits transferred via a local Python HTTP server (`python3 -m http.server`), the native functionality of the binary was turned against the system using the following command payload:

```bash
sudo find . -exec /bin/sh \; -quit
