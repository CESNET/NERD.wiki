# Installation and running

The NERD system is designed mainly for **CentOS 7** system. It can probably run on other systems as well (it mostly works even on Windows, see below), but it may need some changes in installation steps and configuration, which is not tested nor documented.

## Vargant (for development)

For development and testing, it is recommended to use [Vagrant](https://www.vagrantup.com/) with the provided [Vargnatfile](https://github.com/CESNET/NERD/blob/master/Vagrantfile). It creates a VM with CentOS 7 and installs the most needed requirements. The system created by Vagrantfile is not totally complete, but it is sufficient for development in 90% of cases (e.g. there is no user authentication on web and no cron scripts for data updates/cleaning, since it's not expected to run for a long time).

Assuming you have Vargnat installed, all you need to do is:
```
cd <root of NERD git repository>
vagrant up   # create and run the VM
vagrant ssh  # SSH into the VM
```

Inside Vagrant VM, host's current directory (i.e. the git repository) should be mounted to `/vagrant/`.
Run NERDd like this:
```
cd /vargant/NERDd/
python3 nerdd.py /vargant/etc/nerdd.yml
```

To do some data processing, you need to copy some `.idea` files into `/data/warden_filer/warden_receiver/incoming`.

Web interface (provided by Apache) should be accessible on host machine at `localhost:2280`. In case you use Flask's built-in web server on port 5000, it should also be accessible from host machine on port 5000.


## Full installation

There is an [installation script](https://github.com/CESNET/NERD/blob/master/install_centos7.sh) that installs, configures and runs all necessary tools (databases, DNS server, etc.) downloads needed data (e.g. GeoIP data), and configures system (creates user 'nerd', sets up cron scripts) on clean CentOS 7 system. See the script for details.

What the script does *not* do:
* Configuration of Warden client - you first need to register your client to be able to recevie data.
** (For development and testing, warden client is not needed. Instead, copy some `.idea` files to the destination folder manually)
* Create user accounts for web interface / API
** Only local accounts are supported, shibboleth (federated login) is not installed at all.

The core parts of NERD are installed to `/home/nerd/NERD/`.

The web interface should run automatically as part of Apache via WSGI.
To reload it (e.g. after some files are changed), it's sufficient to "update" `wsgi.py`, e.g. `touch /home/nerd/NERD/NERDweb/wsgi.py`.

The main daemon (NERDd) needs to be run manually. Since logging is currently done only to stdout, it is recommended to run it in screen (preferably under user 'nerd'):
```
sudo -u nerd -i
screen -S nerdd
cd /home/nerd/NERD/NERDd/
python3 nerdd.py ../etc/nerdd.yml
```

Similarly, warden_filer needs to be run manually (after it is registered and configured). Again, we recommend to do it in screen under user 'nerd'.

## Running directly on host system (even in Windows)

If you do not mind to install a few things directly into your system, NERD can be run vithout a VM or special server, at least for basic testing of most functionalities.
You only need to install Python 3 (and required packages), MongoDB, PostgreSQL, edit paths and disable some things in configuration and NERDd should be run.
For web interface, use Flask's built-in web server (`python3 nerd_main.py ../etc/nerdweb.yml`) and connect to `localhost:5000`.
