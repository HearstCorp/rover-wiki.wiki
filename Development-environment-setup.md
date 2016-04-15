### Local development setup using Vagrant
Install the following:
* Vagrant - https://www.vagrantup.com/downloads.html
* VirtualBox - https://www.virtualbox.org/wiki/Downloads
* Ansible - brew install ansible (on OS X with Homebrew) - http://docs.ansible.com/intro_installation.html#installing-the-control-machine for other operating systems.

Contact mruttley@hearst.com for the AlchemyAPI key in order to run the classifier. This must be set as an environment variable in `.env` e.g.: `ALCHEMY_API_KEY=L0REM1PUSUM1234567890`

Virtualbox Guest Additions 4.3.20 or later required.

Run vagrant plugin install vagrant-hosts-provisioner to install necessary plugin.

Invoke `vagrant up` and ansible will setup the stack based on `provisioning/main.yaml`

* The base URL is [http://rover.local/](http://rover.local/)

Stack:

* nginx latest (using self-signed SSL/TLS certificate)
* gunicorn latest (using local socket)
* postgresql 9.4.x

### Initial brand data

These can be imported using:

```
./manage.py loaddata brands
```

### Resetting the database

There may be times where you want to reset the database to a clean slate (i.e. remove all data). A django command is available for this: https://docs.djangoproject.com/en/1.8/ref/django-admin/#flush

    ./manage.py flush
