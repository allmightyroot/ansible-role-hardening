# Ansible Role: hardening

[![CI](https://github.com/allmightyroot/ansible-role-hardening/workflows/CI/badge.svg)](https://github.com/allmightyroot/ansible-role-hardening/actions)

## Description

Applies security hardening to Linux systems. This role configures SSH security, kernel parameters, and file permissions to improve the security posture of cloud instances.

**Key responsibilities:**
- SSH daemon hardening (authentication, key exchange, access controls)
- Kernel parameter tuning for network security (IP forwarding, SYN cookies, ICMP redirects)
- Critical system file permission verification and correction

## Requirements

- Ansible >= 2.9
- `community.general` collection >= 5.0.0

## Role Variables

All variables are prefixed with `hardening_` and can be found in `defaults/main.yml`:

### SSH Hardening
- `hardening_ssh_permit_root_login: "prohibit-password"` - Root login policy
- `hardening_ssh_password_authentication: false` - Disable password auth
- `hardening_ssh_pubkey_authentication: true` - Enable public key auth
- `hardening_ssh_permit_empty_passwords: false` - Reject empty passwords
- `hardening_ssh_challenge_response_auth: false` - Disable challenge-response
- `hardening_ssh_x11_forwarding: false` - Disable X11 forwarding
- `hardening_ssh_max_auth_tries: 3` - Max authentication attempts
- `hardening_ssh_client_alive_interval: 300` - Client alive check interval (seconds)
- `hardening_ssh_client_alive_count_max: 2` - Max alive messages before disconnect

### Kernel Security Parameters
- `hardening_kernel_params` - List of sysctl parameters to apply

Includes settings for:
- IP forwarding and routing
- SYN cookie protection
- ICMP redirect handling
- Source route filtering
- Packet logging for suspicious traffic

### File Permissions
- `hardening_set_file_permissions: true` - Verify and set critical file permissions

## Dependencies

None.

## Example Playbook

```yaml
---
- name: Apply security hardening
  hosts: all
  become: yes

  roles:
    - role: hardening
      vars:
        hardening_ssh_password_authentication: false
        hardening_ssh_permit_root_login: "prohibit-password"
        hardening_ssh_x11_forwarding: false
```

## Testing

To test this role locally:

```bash
ansible-playbook tests/test.yml -i tests/inventory
```

To test with Molecule (if configured):

```bash
molecule test
```

## License

MIT-0

## Author Information

Created by allmightyroot
