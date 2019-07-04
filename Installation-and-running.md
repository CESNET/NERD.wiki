# Installation and running

The NERD system is designed mainly for **CentOS 7** system. It can probably run on other systems as well, but it would need some changes in installation scripts and configuration, which is not tested nor documented.

**Note: The documentation below is for the new parallel version, which is currently in the `parallel` branch. It doesn'T apply to the old version currently in the `master` branch.**

## Vargant (for development)

For development and testing, it is recommended to use [Vagrant](https://www.vagrantup.com/) with the provided [Vagrantfile](https://github.com/CESNET/NERD/blob/parallel/Vagrantfile). It creates a VM with CentOS 7, installs and configures all the dependencies and the NERD system itself.
The only thing needed to do manually is to configure connection to Warden and keys for some external services, such as Shodan (but that's usually not needed for a quick test). Than, run NERD backend by starting its supervisor (`systemctl start nerd-supervisor`).

Assuming you have Vagrant installed, all you need to do is:
```
cd <root of NERD git repository>
vagrant up   # create and run the VM
# wait, it may take quite a long time to install everything
vagrant ssh  # SSH into the VM

systemctl start nerd-supervisor
```

There are several web interfaces running in the VM, available from the host:
- NERD web: `http://localhost:8080/nerd/`
- Supervisor GUI: `http://localhost:9001/`
- RabbitMQ management interface: `http://localhost:15672/`

Inside Vagrant VM, the host's current directory (i.e. the git repository) is mounted to `/vagrant/`.

To do some data processing, you need to copy some `.idea` files into `/data/warden_filer/warden_receiver/incoming`.
Or configure warden_filer to read data from a Warden server.

The NERD web interface is run automatically as part of Apache via WSGI. To reload it (e.g. after some files are changed), it's sufficient to "update" `wsgi.py`, e.g. `touch /nerd/NERDweb/wsgi.py`.

*Note: The VM sometimes hangs under high load, e.g. when processing all data from CESNET's Warden. It seems related to kernel and network interface, but I don't know exact reason or solution. Anyway, the Vagrant VM is intended only for quick testing of new features, not for continuous running under high load.*

## Full installation

No single script or step-by-step guide is prepared, yet. Just briefly...

1. Set up a server with clear CentOS 7 installation.
1. Look into Vagrantfile and run the same steps, i.e. copy program files, create `nerd` user, run various scripts from `/install/` directory to install and configure dependencies, etc. Note that some scripts has parameters, some of them should be set differently for production (e.g. you probably don't wnat to enable debug mode in Flask or open Supervisor GUI for public).
1. Configure Warden client (you first need to register your client at Warden server to be able to recevie data).
1. Create user accounts for web interface / API
1. Only local accounts are supported, shibboleth (federated login) is not installed at all by the scripts.


## Installation paths

* All the code (programs, web) is installed into `/nerd/`.
* Configuration is located in `/etc/nerd/`.
* Logs goes to `/var/log/nerd/`.
* Various data, such as blacklists or IDEA messages from warden, are located in subdirectories under `/data/`.
