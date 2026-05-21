# SELinux & AppArmor — Mandatory Access Control

Classic UNIX permissions (`rwx` for owner/group/other) are **Discretionary Access Control (DAC)** — the owner decides who can access what. **Mandatory Access Control (MAC)** is a stronger layer: the kernel enforces policies set by the admin, regardless of file owners.

Two main MAC frameworks on Linux:

- **SELinux** — Red Hat's. Comprehensive, label-based, complex.
- **AppArmor** — Canonical/SUSE's. Path-based, simpler. Default on Ubuntu/Debian.

Both block: "a compromised nginx process cannot read /etc/shadow even if the file system would allow it."

## SELinux (RHEL/CentOS/Fedora default)

### Modes

```bash
$ sestatus
SELinux status:                 enabled
Current mode:                   enforcing       # enforcing | permissive | disabled
```

- **Enforcing** — policy is applied; violations are blocked & logged.
- **Permissive** — violations are logged but not blocked. Useful for testing.
- **Disabled** — turned off (requires reboot to enable).

```bash
$ sudo setenforce 0           # switch to permissive (until reboot)
$ sudo setenforce 1           # back to enforcing
```

Permanent change in `/etc/selinux/config`:

```
SELINUX=enforcing
```

### Labels

Every file and process has a **security context** like `system_u:object_r:httpd_config_t:s0`. The third field (`httpd_config_t`) is the **type** — the most important part.

```bash
$ ls -Z /etc/nginx/nginx.conf
$ ps -eZ | head
$ id -Z
```

Files in `/var/www/` are typed `httpd_sys_content_t` — readable by httpd_t (the nginx/apache process type). Files elsewhere are NOT, by default. This is why "I copied my web files to /home and now nginx 403s" — wrong SELinux type.

### Common operations

```bash
# Set the SELinux type on a file/directory
$ sudo semanage fcontext -a -t httpd_sys_content_t "/srv/web(/.*)?"
$ sudo restorecon -Rv /srv/web

# Allow nginx to listen on a non-default port
$ sudo semanage port -a -t http_port_t -p tcp 8888

# View denials (when something mysteriously doesn't work)
$ sudo ausearch -m AVC -ts recent
$ sudo journalctl _AUDIT_TYPE_NAME=AVC
$ sudo sealert -a /var/log/audit/audit.log         # human-friendly

# Generate a policy to allow a denied action
$ sudo audit2allow -a -M mypol
$ sudo semodule -i mypol.pp
```

### Booleans — simple toggles

Many high-level on/off switches are exposed as booleans:

```bash
$ getsebool -a | head                                    # list booleans
$ getsebool httpd_can_network_connect
$ sudo setsebool -P httpd_can_network_connect on         # -P = persistent
```

### Diagnosing "SELinux is breaking my app"

When a service fails for no obvious reason and SELinux is enforcing:

1. Temporarily set permissive: `sudo setenforce 0`.
2. Reproduce the issue. If it works in permissive, SELinux is the cause.
3. Set back to enforcing: `sudo setenforce 1`.
4. Check denials: `sudo ausearch -m AVC -ts recent`.
5. Fix with `semanage fcontext`, `semanage port`, or a boolean.
6. (Last resort) `audit2allow` to generate a custom policy.

> **Don't disable SELinux permanently** unless you have a strong reason. It's the difference between "we got owned" and "the attacker hit a wall."

## AppArmor (Ubuntu/Debian default)

AppArmor uses path-based **profiles** in `/etc/apparmor.d/`.

### Modes

Each profile is in one of:

- **enforce** — block disallowed
- **complain** — log but allow
- **disabled**

```bash
$ sudo apparmor_status
apparmor module is loaded.
30 profiles are loaded.
27 profiles are in enforce mode.
3 profiles are in complain mode.
```

### Switching modes

```bash
$ sudo aa-enforce /etc/apparmor.d/usr.sbin.nginx
$ sudo aa-complain /etc/apparmor.d/usr.sbin.nginx
$ sudo aa-disable /etc/apparmor.d/usr.sbin.nginx
```

### Profile structure (simplified)

A profile looks like:

```
/usr/sbin/nginx {
  #include <abstractions/base>
  #include <abstractions/nis>

  capability dac_override,
  capability setgid,
  capability setuid,

  /etc/nginx/** r,
  /var/log/nginx/*.log w,
  /var/www/** r,
  /run/nginx.pid w,
}
```

It enumerates files/dirs the program may read/write/execute, plus capabilities. Anything not listed → denied.

### Useful commands

```bash
$ sudo apparmor_status
$ sudo aa-status
$ sudo aa-genprof /path/to/program          # interactive profile generator
$ sudo aa-logprof                            # update profile from recent denials
$ sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.nginx    # reload a profile
```

### Diagnosing denials

```bash
$ sudo journalctl -k | grep apparmor          # kernel messages
$ sudo dmesg | grep -i apparmor
$ sudo aa-notify -s 1 -v                       # interactive notification
```

If your app misbehaves, switch its profile to complain mode, reproduce, watch `journalctl`, then update the profile.

## Other security tools to know about

- **`auditd`** — Linux audit framework. Reads syscalls per your rules. The "I want a log of every file access to /etc/shadow" tool.
- **`Lynis`** — security auditing script for Linux. Run on a new server to get a hardening report.
  ```bash
  $ sudo apt install lynis
  $ sudo lynis audit system
  ```
- **`chkrootkit`**, **`rkhunter`** — scan for known rootkits.
- **`ClamAV`** — virus scanner (mostly for mail / file servers).

## TL;DR

- SELinux (RHEL) and AppArmor (Ubuntu) are MAC layers that constrain processes beyond plain UNIX perms.
- Don't disable them. Diagnose with audit/journal logs and adjust policy with `semanage` / `aa-*`.
- `setenforce 0` for temporary SELinux debugging only.
- Run `Lynis audit system` on any new server to find quick wins.

---

## Practice tasks

1. Check whether SELinux or AppArmor is in use on your distro.
2. On RHEL/Fedora: list current SELinux booleans related to `httpd`.
3. On Ubuntu: list AppArmor profiles in enforce mode.
4. Install Lynis and run an audit. Note the top 5 recommendations.
5. (Advanced) Generate an AppArmor profile for a custom script with `aa-genprof`.
6. Read one denial in `journalctl -k | grep -i apparmor` (or `ausearch -m AVC`) and explain it.

➡️ Section complete! Next: [15 — Advanced](../15-advanced/)
