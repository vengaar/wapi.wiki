
**ONLY on devel branch**

**The button update facts doesn't works because sw2 query in ansible-ws is not yet implement**

## Configuration Ansible

By default wapi copy the default ansible configuration `/etc/ansible/ansible.cfg` in the home of user used by WAPI as ansible user configuration (`~/.ansible.cfg`)

By this way you can have dedicated ansible configuration for WAPI.

During installation the WAPi user ansible.cfg is updated to enable json facts caching in `~/ansible-facts/`

~~~ini
fact_caching_connection = ~/ansible_facts
fact_caching = jsonfile
~~~

If you want continue to use default configuration you have just to remove the `~/.ansible.cfg`

## WAPI liftree configuration

The folder `~/.ansible.cfg` as been added in the liftree WAPI configuration `~/wapi/liftree/liftree.conf`

And a mapping is done on the files under facts folder and a dedicated renderer/template.

## Test

After install, update facts for a host

~~~bash
sudo su - wapi
ansible -m setup localhost
~~~

In the WAPI search, type `localhost`. You must have a result for `ansisble_facts` category

