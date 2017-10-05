NERD system consists of the following components:
* **NERDd** - modular daemon which does most of the data processing.
  * Core components - UpdateManager, database wrappers, Scheduler, ...
  * NERD modules (plug-ins) - various modules for acquiring or computing attributes of entites
* **NERDweb** (frontend)
  * Web frontend - server part in Flask, client part HTML, CSS, JavaScript (no frameworks, just a few JS libraries)
  * REST API - written in Flask ([docs](https://gist.github.com/vaclavbartos/062185eab6688d2c20cb1e4eff421947)).
  * User database
* **Entity database** - main database storing records of IP addresses and other entities
* **Event database** - stores a copy of each alert (IDEA message) received from Warden
* **Cron scripts** - various shell scripts run by cron, e.g. for removing old records from DB, downloading blacklists and GeoIP database, etc.
* Configuration, various data files, ...

Besides the main NERDd daemon and web server (running in Apache via WSGI), the following programs/tools/scripts must be installed, configured and running:
* MongoDB - used for Entity database
* PostrgeSQL - used for Event database and by web for user accounts
* DNS server (e.g. BIND) - some data are available as downloadable DNS zones, they're loaded into a local DNS server which is then queried by NERD; it also relays other DNS queries (hostname resolution, DNSBL)
* Warden filer - periodically downloads alerts from [Warden](https://warden.cesnet.cz) to a directory, where they're picked up by EventReceiver module.

The architecture is depicted on the following picture:

<img src="https://github.com/CESNET/NERD/raw/master/doc/architecture.png" width="750px" alt="Architecture">