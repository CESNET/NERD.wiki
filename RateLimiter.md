Rate limiting in NERD is implemented by `RateLimiter` class ([/NERDweb/ratelimit.py](https://github.com/CESNET/NERD/blob/master/NERDweb/ratelimit.py)). It's based on [token bucket](https://en.wikipedia.org/wiki/Token_bucket) algorithm.

One `RateLimiter` object should be instantiated for each resource with limited access (currently used only for web/API access in NERD; it is therefore instantiated only once in `nerd_main.py`).

For each user, there is a `bucket_size` and `token_per_sec` parameters, which specify initial/maximum number of tokens and the rate at which tokens are added. Numbers of tokens per each active user are stored in Redis database.

The algorithm is not implemeted naively - tokens are not added to Redis counters regularly. Only when a request is made by the user, the current number of tokens is computed from the last number and time from last request.

Algorithm - when a request is attempted:
* Get `bucket_size` and `token_per_sec` of the user - may be set in user database, default values from global configuratios are used if not; the values are cached in Redis (keys `<user>:bs` and `<user>:tps`)
* Try to load number of tokens and time of last request for the user (Redis keys `<user>:c` and `<user>:t`)
  * If they don't exist, set the number of tokens to user's bucket size
  * If they do exist, compute how many token there should be, based on current time, time of last query and last number of tokens
* Store current number of tokens and current time into Redis
* If `current number of tokens > cost` (`1` by default), retrun True (success), otherwise return False (rate-limit exceeded)

Rate-limiting is configured in [nerdweb.yml](https://github.com/CESNET/NERD/blob/master/etc/nerdweb.yml#L50), group `rate-limit`. It contains:
- Redis connection parameters (hostname, port, database index). It's recommended to use separate database (DB index or Redis instance) for these purposes.
- Default `bucket_size` and `token_per_sec`.

User-specific `bucket_size` and `token_per_sec` can be configured in user database - fields `rl_bs` and `rl_tps`.

To disable rate-limiting for some account, set `rl_tps` to infinity (`'Infinity':float` in PSQL).

**TODO:** Option to wait until enough tokens are available to make a request, instead of returning the error.
