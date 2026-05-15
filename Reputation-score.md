Each IP address is assigned a _reputation score_, a single number summarizing the level of threat the address poses. The calculation combines information from multiple detection sources and takes into account the number of reported events, the number of independent detectors, the age of the observations and the trustworthiness of each source. The score takes values between 0.0 (no events) and 1.0 (worst case).

The reputation score is computed as follows:

### 1. Source data

For each source module `m` and each day `d` of the given time window (usually 14 days), prepare the following:
 * `n_events(m, d)` - Number of events (or blacklist records, OTX pulses, etc.) reported within the day which have the evaluated IP address listed as the source.
 * `n_detectors(m, d)` - Number of distinct detectors (e.g. Warden nodes or DShield targets) that reported those events. _Note: some modules do not provide this information. In such cases, only the event count is used._

Module parameters:
 * `s_events(m)` - Saturation threshold for events - determines how many events (from the given source) indicate a high probability of malicious activity.
 * `s_detectors(m)` - Saturation threshold for detectors.
 * `trust_factor(m)` - Weight expressing how strongly the source contributes to the final reputation.

### 2. Daily source reputation

Compute daily reputation scores:

`rep_src(m, d) = (1 - 1/2^(n_events(d)/s_events(m))) * (1 - 1/2^(n_detectors(d)/s_detectors(m)))`

If detector information is unavailable for the given source, the second component is omitted.

For reference, the function used to transform the number of events/nodes to the interval [0 - 1] looks like this:

<img src="img/rep_score_transform_func.gif" width="185" height="132">

### 3. Time aggregation

The final source reputation `rep_src(m)` is computed as a weighted average of the daily values, where the most recent observations have the highest weight and older observations gradually decay (either linearly, or using exponential half-life decay).

### 4. Final reputation score

The final reputation score combines all source reputations using a probabilistic model.

#### Step 1 - Probability that the IP is benign

For each source module `m`:

`p_ok(m) = 1 - rep_src(m) * trust_factor(m)`

Then, compute the combined probability that the IP address is not malicious:

`p_ok = prod(p_ok(m))`

#### Step 2 - Final Reputation

The final reputation score is computed as `rep = 1 - p_ok` and represents the estimated probability that the IP address is malicious.

