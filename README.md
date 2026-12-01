# httpwall.httpwall

The role `httpwall.httpwall.httpwall` installs the HTTPWall script from its signed repository on Debian, Ubuntu
and the RHEL family, writes `/etc/httpwall/httpwall.toml` when `httpwall_config` is given (checked with
`httpwall config check` before it is written), and starts the services.

```sh
ansible-galaxy collection install git+https://github.com/httpwall/ansible.git,v0.1.0
```

or in `requirements.yml`:

```yaml
collections:
  - name: https://github.com/httpwall/ansible.git
    type: git
    version: v0.1.0
```

```yaml
- hosts: web
  become: true
  roles:
    - role: httpwall.httpwall.httpwall
      vars:
        # httpwall_channel: stable, or beta for pre-releases; httpwall_version: "1.2.3" pins a version.
        httpwall_channel: stable
        httpwall_version: ""
        httpwall_config: "{{ lookup('file', 'httpwall.toml') }}"
```

The role is MIT licensed; the script it installs is freeware under its EULA.
