### create ansible playbook (play-book.yml)

```yml
- hosts: tag_stack_name_qs_dmitry_dgqt:&tag_layer_dynamic_slave
  tasks:
      - name: "debug task"
        debug: msg="debug message"

      - name: "copy config"
        tags:
            - t1
        copy: src=./config.yml dest=/tmp/config.yml
```

#### run playbook
> ansible-playbook -i /etc/ansible/ec2.py pb.yml

#### run with particular user
> ansible-playbook -i /etc/ansible/ec2.py pb.yml --ask-pass -u root

#### run with tag
> ansible-playbook -i /etc/ansible/ec2.py pb.yml -tags "t1"

#### check using ansible
> ansible -i /etc/ansible/ec2.py 'tag_stack_name_qs_dmitry_dgqt:&tag_layer_dynamic_slave' -b -m raw -a "ls /tmp/"

#### run ansible for single host
> ansible all -i 10.2.86.225, -m raw -a "ls /tmp/"


### run for specified hosts

#### create file hosts with content
``` test
[servers1]
10.2.79.254
```
> ansible servers1 -i hosts -s -m raw -a "hostname -i"
