This page describes proposal of a new, more paralelized and scalable version of NERD.

In this new version, NERD runs as a set of collaborating processes on a single or multiple machines, rather than a single multithreaded process that is in the current version. Communication between processes is done primarily by RabbitMQ queues and Redis. See the figure below.

![Architecture scheme](https://github.com/CESNET/NERD/raw/master/doc/arch-parallel.png)

_**TODO:** Think about terminology, how to call different parts of the system (processes, components, modules, plugins, etc.)_

Most of the processing is done in a set of worker processes (*Workers*). Each Worker reads a queue of tasks (*update requests*) and performs all requested changes on given entities and calls related handler functions from NERD modules. Work is distributed to Workers based on a hash of entity ID, so each entity is always processed by the same Worker (this avoids a need for locking and other concurrency issues).

Other set of processes are *primary inputs*, currently only *Warden recevier* (others may be added in the future). The Warden receiver reads IDEA messages from Warden server, stores them into *EventDB* and issues update requests (containing updates of IP addresses reported) to the main task queue.

*Updater* process periodically issues update requests to the main queue to perform periodic updates of existing entities (including removing old ones).

All *NERD modules* (i.e. modules for computing attributes of entities or fetching data from external sources) run inside Worker processes. Therefore, each module exists in many instances (one per Worker). If a module needs to load some data into memory (e.g. a blacklist or a geolocation database), it must either be done again in every instance or the data may be loded into Redis and queried from the module when needed. The Redis variant is preferable, especially for large datasets. However, a particular way of getting data is to be decided for each module separately.

Many modules needs to periodically download some data form external sources into a local file or Redis - this is done by *download scripts* running as separate processes. If data are downloaded into files, a module must be notified (e.g. through a specail RabbitMQ queue) when a new file is available. If data are loaded into Redis, an old version should be replaced by a new one atomically (using Redis transaction), no notification is usually needed.

All the processes are controlled by *[Supervisord](http://supervisord.org/)*. Currently, everthing is intended to run on the same machine, but the design of all components should try to keep migration to multiple machines easy (i.e. avoid any communication between components except through RabbitMQ and the databases).

## Tasks needed for migration:

**General**

- [x] Rewrite Update manager to read & write to RabbitMQ queue
- [x] Rewrite NERDd to a Worker process containing only Update manager, modules, scheduler(?), EntityDB wrapper (any maybe some other minor parts)
- [x] Rewrite Warden receiver to run as separate process writing to RabbitMQ queue
- [x] Rewrite Updater to run as separate process writing to RabbitMQ queue
- [ ] Write configuration for Supervisord
- [ ] Write deployment scripts (automatic installation and configuration of everyting)

**Modules**

Some modules currently have some internal state shared across worker threads, which is a problem in the new version. The state data should be moved to Redis (or some other solution must be found).

- Modules that probably won't need any change: BGPRank, Cleaner, DNSResolver, EML_ASN_Rank, EventCounter, EventTypeCounter, HostnameClass, Reputation, Shodan, Tags
- **EventReceiver** - will become a "primary data source" component, not a module (see related task above)
- **CaidaASClass** - loads a file into dict
  - _either change to loading into Redis, or load it from file in every instance, but implement notification about new version of the file_ (notifikace není potřeba, ta data už se neaktualizují; a načítání ze souboru zatím zas tak nevadí)
- **DNSBL** - the only internal state is number of request per day
  - [x] rewrite to use a new EventCountLogger (which should store the counts in Redis)
- **Geolocation** - loads geolocation DB from file
  - [ ] Implement a way of notification about a new file (keep loading from file into memory, Redis can't help here)
  - [ ] Implement a script for periodic downloading of new DB file.
- **LocalBL** - loads blacklists form file into memory
  - [x] Reimplement to query blacklists in Redis (done by VB)
  - [x] Implement a script to periodically download blacklists and put them into Redis (done by VB, uses option 2 below)
- **Updater** - handler function add_nru_fields can stay as it is (as part of Updater module), issuing of update requests / evetns will be moved to separate Updater process
  - [x] Remove parts covered by the separate process, i.e. only keep add_nru_fields in the module.
- **Whois** - loads some files into memory
  - [ ] Either reimplement to keep data in Redis, or keep loading form file in each instance and just implement notification for new version of file
  - [ ] Implement a script to periodically download new data (and put them into Redis if needed) (downloading script done, it just needs to be called periodically somehow)

In several cases, a script to periodically download data into files/Redis is needed. A common practice to do this needs to be defined (hasn't been decided yet) ...
1. Implement single-run scripts and run them periodically by cron
    - ➕ simple
    - ➖ in case of outage or newly installed server, scripts must be run manually
    - ➖ can't run under supervisord
1. Implement scripts as continuously-running daemons with their own scheduler inside
    - ➕ can implement a logic to check whether data has been already downloaded and are recent enough and automatically download them upon start if not
    - ➕ can run under supervisord
    - ➖ complicated to implement each script
1. Implement a common wrapper with the scheduler and a set of "plugins" for downloading and parsing data
    - both pluses of previous one
    - ➕ easy to implement each script (plugin)
    - ➖ complicated to design and implement the wrapper

