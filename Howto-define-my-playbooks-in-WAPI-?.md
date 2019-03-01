
For example, for the company `dahu` with playbook under subversion

* Deploy your playbooks on the wapi server some where WAPI can read them.

~~~
sudo su - wapi
mkdir -p dahu/{data,liftree}
cd dahu/data
svn export https://.../playbooks
# git clone ..
# rsync ...
# scp ...
~~~

* Create a liftree app to define where find the playbooks

~~~
sudo su - wapi
touch dahu/liftree/liftree.conf
~~~

with the yaml below as content of your `liftree.conf`.

~~~
folders:
  - name: dahu playbooks
    path: ~/wapi/dahu/data/playbooks
    excludes:
      - .*.retry$
mappings:
  - path: "^.*/wapi/wapi/dahu/data/playbooks/\\w*.yml$"
    renderer: playbook
~~~

* Declare your liftree app to liftree.

~~~
echo "name: /home/wapi/dahu/liftree" > /etc/liftree/conf.d/90-dahu.conf 
~~~