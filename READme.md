# ONTAP Select Setup

This repository contains an Ansible starting point for storage and network
configuration. It includes a sample playbook, collection requirements, and role
directories for NetApp ONTAP, NetApp Element, Cisco Nexus, and Mellanox switches.

## Repository contents

- `sample_playbook.yml`: a playbook template to adapt to your environment.
- `collections/requirements.yml`: the listed Ansible collection requirements.
- `hosts`: a placeholder inventory file.
- `roles/`: role directories and example Mellanox switch settings and tasks.

## Before using

This repository is a **starting point, not a complete deployment**. The sample
playbook references `vars/main.yml` and `tasks/main.yml`, which are not included.
The ONTAP, Element, and Nexus task files are placeholders. The Mellanox role
references additional task files that are not included.

Install Ansible and the required collections, then supply an inventory,
playbook variables, and the missing tasks appropriate to your environment.
Review the example Mellanox defaults, including IP addresses and interface
names, before using them. Store credentials securely and do not commit them.

```bash
ansible-galaxy collection install -r collections/requirements.yml
```

Review and test any completed playbook in a suitable environment before
applying configuration to storage systems or switches.

## License

By accessing, downloading, installing or using the content in this repository,
you agree to the terms laid out in the [License](LICENSE.TXT) file.

There are restrictions on creating or sharing derivative works using this
content. Read the [License](LICENSE.TXT) before using it. If you do not agree
to all the terms, do not access, download or use the content in this repository.