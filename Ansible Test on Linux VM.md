# Ansible Test on Linux VM

# Ansible sets up many machines the same way from one file. 

# •	Inventory: the list of machines.
# •	Playbook: the steps to run on them.
# •	Idempotent: running it twice changes nothing the second time.
# •	Serial: how many machines to update at once, so a bad update doesn’t hit everyone.

# Install the tools on a linux VM, then create the two files:

sudo apt install -y ansible
docker --version || sudo apt install -y docker.io
vim inventory.ini
vim deploy.yml
inventory.ini, to practice on the VM itself:
[edge]
localhost ansible_connection=local

# deploy.yml:
- name: Deploy with health check and rollback
  hosts: edge
  become: true
  serial: 1
  vars:
    new_tag: "1.28"
    old_tag: "1.27"
  tasks:
    - name: Install Python library Ansible needs for Docker
      ansible.builtin.apt:
        name: python3-requests
        update_cache: true

    - name: Deploy and verify
      block:
        - name: Start new version
          community.docker.docker_container:
            name: web
            image: "nginx:{{ new_tag }}"
            ports: ["8088:80"]
            restart_policy: unless-stopped
        - name: Health check
          ansible.builtin.uri:
            url: http://localhost:8088
          register: result
          until: result.status == 200
          retries: 5
          delay: 3
      rescue:
        - name: Roll back
          community.docker.docker_container:
            name: web
            image: "nginx:{{ old_tag }}"
            ports: ["8088:80"]
            restart_policy: unless-stopped
        - name: Report the failure
          ansible.builtin.fail:
            msg: "Deploy failed, rolled back to {{ old_tag }}"

# Run it:
ansible -i inventory.ini edge -m ping
ansible-playbook -i inventory.ini deploy.yml -K
curl -I http://localhost:8088

# 1.	A good run ends with failed=0.
# 2.	Change the health check port to 9999 and run it again. Expect rescued=1 and failed=1, with nginx:1.27 running.
# 3.	Change the port back to 8088.
# 4.	For a real second machine with Docker and SSH, run ssh-copy-id USER@REAL_IP. Then use REAL_IP ansible_user=USER in the inventory.
# Explain it this way: UNREACHABLE means Ansible never got onto the machine, so check the name, IP, network and SSH. FAILED means it connected but a step broke, so check that step.
