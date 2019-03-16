
You can add authentication on wen pages and/or WS.

In the both case you have to update the apache configuration to update the `Directory`section.

The procedure is the same, only the file and the `Directory` section change.

If you want have your own script, see wsgi documentation 
[https://modwsgi.readthedocs.io/en/develop/user-guides/access-control-mechanisms.html#apache-group-authorisation]()
to use `AuthBasicProvider wsgi`

## Add authentication on web interface with custom script

You have to update the apache configuration of liftree

* for ubuntu `/etc/apache2/conf-available/liftree.conf`
* for fedora `/etc/httpd/conf.d/liftree.conf`

and replace 

~~~http
<Directory /home/wapi/liftree/wsgi>
  Require all granted
</Directory>
~~~

by

~~~http
<Directory /home/wapi/liftree/wsgi>
  WSGIPassAuthorization on
  AuthType Basic
  AuthName "WAPI"
  AuthBasicProvider wsgi
  WSGIAuthUserScript your_pythons_cript_auth.py 
  Require valid-user
</Directory>
~~~

## Add authentication web service with custom script

You have to update the apache configuration of ansible-ws

* for ubuntu `/etc/apache2/conf-available/ansible-ws.conf`
* for fedora `/etc/httpd/conf.d/ansible-ws.conf`

and replace 

~~~http
<Directory /home/wapi/ansible-ws/wsgi>
  Require all granted
</Directory>
~~~

by

~~~http
<Directory /home/wapi/ansible-ws/wsgi>
  WSGIPassAuthorization on
  AuthType Basic
  AuthName "WAPI"
  AuthBasicProvider wsgi
  WSGIAuthUserScript your_pythons_cript_auth.py 
  Require valid-user
</Directory>
~~~

## Python auth script

The minimal auth.py script must contain a method 

~~~py
def check_password(environ, user, password):
    if user == 'wapi':
        if password == 'wapi':
            return True
        return False
    return None
~~~


