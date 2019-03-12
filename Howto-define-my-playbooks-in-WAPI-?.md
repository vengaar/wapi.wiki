
For example, for the company `dahu` with playbook under subversion

* Deploy your playbooks on the wapi server some where WAPI can read them.

~~~bash
sudo su - wapi
mkdir -p dahu/{data,wapi}
cd dahu/data
svn export https://.../playbooks
# git clone ..
# rsync ...
# scp ...
~~~

* Create a liftree app to define where find the playbooks

~~~bash
sudo su - wapi
touch dahu/wapi/liftree.conf
~~~

with the yaml below as content of your `liftree.conf`.

~~~yaml
# Declare your data folder wuth you data as reachable.
folders:
  - name: dahu playbooks
    path: ~/wapi/dahu/data/playbooks
    excludes:
      - .*.retry$
# Indicate how indentify your playbooks as playbooks
# Of course, you can update the regex according to your needs
mappings:
  - path: "^.*/wapi/dahu/data/playbooks/\\w*.yml$"
    renderer: playbook
~~~

* Declare your liftree app to liftree.

~~~bash
echo "name: /home/wapi/dahu/wapi" > /etc/liftree/conf.d/90-dahu.conf 
~~~