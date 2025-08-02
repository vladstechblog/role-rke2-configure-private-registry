role-rke2-configure-private-registry
=========

**This role is specific to BigBang software factory configuration.**

Configures RKE2 TLS and registry mirroring for a use with a
private registry.  The private registry mirroring is fspecific
to Registry1 (registry.dso.mil and registry1.dso.mil) domains.


Requirements
------------

- TLS CA to validate the registry is present on the Ansible controller.

Role Variables
--------------

- `registry_dso_host`: registry.dso.mil
- `registry1_dso_host`: registry1.dso.mil
- `local_registry_url`: private registry address (see example playbook)
- `local_registry_hostname`: privaty registry hosname (see example playbook)
- `path_to_local_ca_file`: local path to CA used to validate private registry
  TLS certificates (stored locally on an Ansible controller)


Dependencies
------------

A list of other roles hosted on Galaxy should go here, plus any details in regards to parameters that may need to be set for other roles, or variables that are used from other roles.

Example Playbook
----------------

```yaml
- name: configure RKE2 containerd registry
  hosts: rke2_nodes
  become: yes

  roles:
    - role: role-rke2-configure-private-registry
      registry_dso_host: registry.dso.mil
      registry1_dso_host: registry1.dso.mil
      local_registry_url: "https://cp01.rke2.mylocal:8443"
      local_registry_hostname: "cp01.rke2.mylocal:8443"
      path_to_local_ca_file: "{{ playbook_dir }}/common_files/registry/tls/cacert.pem"
```

License
-------

BSD

Author Information
------------------

https://vlads.tech
