# Compliance

The RHEL hosts are scanned with OpenSCAP against the ANSSI-BP-028 profiles from `scap-security-guide`.
Rules the hardening role deliberately does not implement are excluded in `tailoring.xml`, with the reasons listed below.

## Profiles

| Tailored profile | Based on | Status |
|---|---|---|
| `anssi_minimal_homelab` | `anssi_bp28_minimal` | All selected rules pass |
| | `anssi_bp28_intermediary` | Not tailored yet |

## Exceptions

| Rule ID | Profile | Reason |
|---|---|---|
| `accounts_password_pam_unix_rounds_system_auth` | minimal | Setting `rounds=` needs a custom authselect profile, which stops receiving RHEL updates to the base profile. The expected cost factor (11, yescrypt maximum) is also expensive on 2 GB VMs. It only affects passwords changed with `passwd`: account passwords are set by Ansible, and `/etc/shadow` is readable only by root. |
| `accounts_password_pam_unix_rounds_password_auth` | minimal | Same as above. |

Rules are tagged with their rule ID in `roles/rhel_hardening/tasks/`. To find the task for a rule, search the role for its rule ID: `grep -rn <rule_id> roles/rhel_hardening/`.

## Scanning

Run on the host to scan. Needs `openscap-scanner` and `scap-security-guide`.

```
sudo oscap xccdf eval \
  --tailoring-file tailoring.xml \
  --profile xccdf_org.ssgproject.content_profile_anssi_minimal_homelab \
  --report report.html \
  /usr/share/xml/scap/ssg/content/ssg-rhel10-ds.xml
```

Reports contain host details (hostnames, IPs, users, package versions) and are not committed.

## Regenerating the tailoring file

Needs `openscap-utils` (provides `autotailor`) on one host. Regenerate after a `scap-security-guide` update renames rules, or to add exceptions.

```
autotailor \
  --unselect accounts_password_pam_unix_rounds_system_auth \
  --unselect accounts_password_pam_unix_rounds_password_auth \
  --new-profile-id anssi_minimal_homelab \
  /usr/share/xml/scap/ssg/content/ssg-rhel10-ds.xml anssi_bp28_minimal > tailoring.xml
```

Last generated: 2026-12-21, `scap-security-guide` version: 0.1.83-1.el10_3
