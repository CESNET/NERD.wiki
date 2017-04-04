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
`events`            | special (see below) | Meta-information about reported alerts/events. Number of events per day and category, unique reporting nodes per day, totals over various time ranges. |
`ts_last_event`     | datetime, plain    | Timestamp of last reported event (used for DB cleaning)
`hostname`          | string, plain | Hostname associated to IP address, acquired by PTR DNS query, `None/null` if the query returned `NXDOMAIN` or another error
`geo.ctry`          | string, plain | Geolocation - country code (2-letter code defined by [ISO 3166](https://en.wikipedia.org/wiki/ISO_3166-1#Current_codes)). Geolocation is based on [MaxMind GeoLite2 City DB](http://dev.maxmind.com/geoip/geoip2/geolite2/).
`geo.city`          | string, plain | Geolocation - city
`geo.tz`            | string, plain | Geolocation - timezone (as a string, e.g. Europe/Prague)
`blacklists`        | special (see below) | Presence of IP on various blacklists at various times.
`as_maxmind.num`    | int, plain    | AS number according to [MaxMind GeoLite ASN DB](http://dev.maxmind.com/geoip/legacy/geolite/).
`as_maxmind.description` | string, simple | AS name/description according to [MaxMind GeoLite ASN DB](http://dev.maxmind.com/geoip/legacy/geolite/).
`as_rv.num`         | int, plain    | AS number according to [RouteViews](http://www.routeviews.org/) and their DNS zone mapping IPs to origin ASNs (originas.bz2 [here](http://archive.routeviews.org/dnszones/)).
`as_rv.description` | string, plain | Name of ASN in `as_rv.num` according to [CIDR report](http://www.cidr-report.org/) ([data file](http://www.cidr-report.org/as2.0/autnums.html))
`caida_as_class`    | string, conf  | Class of IP's ASN according to [CAIDA AS classification dataset](http://www.caida.org/data/as-classification). May be `access` (transit or access network), `enterprise`, `content` or `unknown`. Confidence is set based on source of data (peerDB or inferred by machine learning) and whether as_maxmind.num and as_rv.num are both set and equal or not.
`hostname_class`    | list of plain strings | Classes/tags derived from hostname, either based on well-known domain names, or on matching a configured regular expression. May be `research_scanner`, `dynamic`, `nat`, etc. (configurable in nerdd.cfg)
`rep`               | float, plain  | Reputation score. (Experimental) Simple computation based on non-lineraly tranformed number of events and number of nodes per day, with linearly decreasing weight of older days (up to 14 days). Currently treats all alert categories the same.

# `asn` attributes

Attributes specific for records of type `asn`.

TODO

# Special formats of attributes

## `ip:events`
TODO

## `ip:blacklists`
TODO
