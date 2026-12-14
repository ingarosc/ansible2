# How to 

```bash
# Start / stop 
ansible-playbook -i inventory/otn.ini playbooks/start_remote_program.yml -f 100 -T 60 -kK 
ansible-playbook -i inventory/otn.ini playbooks/stop_remote_program.yml -f 100 -T 60 -kK


# Add 
--limit group_name,pc_name_lowercase

# Limit
--limit !group,!or_hostname
```

## Once off 
```bash
ansible-playbook -i inventory/otn.ini playbooks/nvidia.yml -f 100 -T 60 -kK --limit otn-inst01,otn-db04

```