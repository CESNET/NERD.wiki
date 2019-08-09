This page lists all attributes that may occur in entity records. Some are specific for a particular entity type ([list of entity types](Data-model#organization-of-database)), some are generic.

# Generic attributes

Attributes that are used for multiple entity types.

attribute name | entity types | [type/format](Data-model#generic-formats-of-attribute-values) | description |
-------------- | ------------ | ------------------------------------------------------------- | ----------- |
`_id`            | all          | [depends on entity type](Data-model#organization-of-database) | Identification of entity (e.g. IP address, AS number)
`ts_added`       | all   | datetime, plain | Time of record creation
`ts_last_update` | all   | datetime, plain | Time of last update of the record
`_nru4h`         | all   | datetime, plain | Time of next planned update of the record (4 hour interval). (NRU = Next Regular Update)
`_nru1d`         | all   | datetime, plain | Time of next planned update of the record (1 day interval).
`_nru1w`         | all   | datetime, plain | Time of next planned update of the record (1 week interval).

Note: Attributes starting with an underscore (`_`) are for internal purposes only and are normally not shown in Web frontend as entity attributes.

# `ip` attributes

Attributes specific for records of type `ip`.

attribute name | [type/format](Data-model#generic-formats-of-attribute-values) | description
-------------- | ------------------------------------------------------------- | -----------
`events`            | list-of-objects, key: `date,cat,node` | Number of events for each date, category and node.
`events[].date`     | string `YYYY-MM-DD` | Date of events (according to DetectTime in UTC)
`events[].cat`      | string    | Category of events (as in IDEA format, without dots, multiple Categories in an event are joined by `+`, e.g. `AttemptExploit+Malware`)
`events[].node`     | string    | Name of source which reported the events (`Node[-1].Name` in IDEA)
`events[].n`        | int       | Number of events in day `day` with category `cat` and node name `node`
`events_meta`       | _(group)_ | _Other meta-information about reported alerts/events._
`events_meta.total` | int       | Total number of events in the DB for this IP (within last 90 days by default)
`events_meta.total{1,7,30}` | int | Total number of events in last 1, 7, 30 days, respectively. _(Note: events received in N previous whole days and in the current day are counted; for example, `total1` may span 24 to 48 hours, depending on time of the query)_
`last_activity`     | datetime  | Timestamp of last reported event
`_keep_alive`       | _(group)_ | All keep alive tokens, which are used for cleaning purposes
`_keep_alive.warden`| datetime  | Timestamp of expiration of the IP alert from Warden
`_keep_alive.misp`  | datetime  | Timestamp of expiration of the IP alert from MISP
`hostname`          | string    | Hostname associated to IP address, acquired by PTR DNS query, `None/null` if the query returned `NXDOMAIN` or another error
`geo`               | _(group)_ | _Geolocation info (based on [MaxMind GeoLite2 City DB](http://dev.maxmind.com/geoip/geoip2/geolite2/))._
`geo.ctry`          | string    | Country code (2-letter code defined by [ISO 3166](https://en.wikipedia.org/wiki/ISO_3166-1#Current_codes)).
`geo.city`          | string    | City
`geo.tz`            | string    | Timezone (as a string, e.g. Europe/Prague)
`bl`                | list-of-objects, key: `n` | Presence of IP on various blacklists at various times.
`bl[].n`            | string    | Name of the blacklist.
`bl[].v`            | int (0 or 1) | Whether IP was present on the blacklist when last queried.
`bl[].t`            | datetime  | Timestamp of the last query of the blacklist.
`bl[].h`            | list of datetime | Timestamps of queries with positive results, i.e. the IP was present on the blacklist.
`as_maxmind`        | _(group)_ | _AS information according to [MaxMind GeoLite ASN DB](http://dev.maxmind.com/geoip/legacy/geolite/)._
`as_maxmind.num`    | int       | AS number
`as_maxmind.description` | string | AS name/description
`as_rv`             | _(group)_ | _AS information according to RouteViews and CIRD report_
`as_rv.num`         | int       | AS number (source: [RouteViews](http://www.routeviews.org/)'s DNS zone mapping IPs to origin ASNs (originas.bz2 [here](http://archive.routeviews.org/dnszones/)).
`as_rv.description` | string    | Name of ASN in `as_rv.num` (source: [CIDR report](http://www.cidr-report.org/) ([data file](http://www.cidr-report.org/as2.0/autnums.html)))
`caida_as_class`    | string, conf  | Class of IP's ASN according to [CAIDA AS classification dataset](http://www.caida.org/data/as-classification). May be `access` (transit or access network), `enterprise`, `content` or `unknown`. Confidence is set based on source of data (peerDB or inferred by machine learning) and whether as_maxmind.num and as_rv.num are both set and equal or not.
`hostname_class`    | list of strings | Classes/tags derived from hostname, either based on well-known domain names, or on matching a configured regular expression. May be `research_scanner`, `dynamic`, `nat`, etc. (configurable in nerdd.cfg)
`rep`               | float     | Reputation score. (Experimental) Simple computation based on non-lineraly tranformed number of events and number of nodes per day, with linearly decreasing weight of older days (up to 14 days). Currently treats all alert categories the same.
`tags`              | special (TODO) | Various tags assigned to the IP.

# `asn` attributes

Attributes specific for records of type `asn`.

TODO

# Special formats of attributes

N/A
