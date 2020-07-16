_Have a look [here](https://metricq.github.io/metricq-rpc-docs) for a interactive version of this document._

# Commands

* Command names are in `prefix.snake_case`.
* Command parameters and return in JSON are in `lowerCamelCase`.
* The token of the sender is encoded in the `app_id` header.
* All commands use `function` attribute in JSON for the command.
* All `dataServerAddress` strings may be either
  * A full amqp(s) url. In that case, clients add their own credentials from the management address
  * A string beginning with `vhost:` followed by the name of a vhost. In that case, clients use the management address as base and change only the vhost

## General

### discover (manager -> any client)

A broadcast request to any client on the network. Clients respond with their status (alive/dead?) and with information on how long they have been running.

in:

* N/A

out:

* `alive: bool` (optional, assume client is alive if missing)
* `currentTime: ISO date` (optional)
* `startingTime: ISO date` (optional)
* `uptime: number of seconds` (optional, assume number of seconds between `startingTime` and `currentTime`)
* `metricqVersion: string` (optional, a free-form version string of the client-library in use, e.g. `"metricq-python/1.1.5"`)

### config (manager -> any client who is interested in a config)

This is the dynamic equivalent to a 'config' attribute from a '*.register' return.

in: the config `object` directly as a whole

out:

* N/A

### get_metrics (any client -> manager)

* `selector: string or array` (optional, string: regex for filtering, array: list of names)
* `prefix: string` (optional, string: filter result by prefix)
* `format: string` (optional, `"array"` or `"object"`, default: `"array"`)
* `historic: bool` (optional, limit result to either historic (`true`) or non-historic metrics (`false`), omit or use `null` for no filtering)
* `limit: int` (optional, limit number of results, default: unlimited)

out:

* `metrics: array or object` (as requested by `format`)
* If `metrics` is an `array`, list of metric ids that are provided by the source
* If `metrics` is an `object`, an object where the key is metric id and value is an object with meta data

`prefix` is only allowed if `selector` is not given.
If none of `selector`, `prefix`, or `historic` is given, all metrics are returned.

### get_configs (any client -> manager)

* `selector: string or array` (optional, string: regex for filtering, array: list of names)

out:

* `configs: object with {token: config}`

If `selector` is not given, all configs are returned.

## db

### db.register (db -> manager)

in:
* N/A

out:

* `dataServerAddress: string`
* `dataQueue: string`
* `historyQueue: string`
* `config: object`

### db.subscribe (db -> manager)

in:

* `metrics: array` The individual elements are either strings or a dict with `{name: <metric name>, input: <special input metric name>}`. In the latter case, queue bindings for the data queue will use `input`, while queue bindings for the history request queue will use `name`.
* `metadata: bool` (optional, default True) include metadata in response

out:

* `dataServerAddress: string`
* `dataQueue: string`
* `metrics: object or array` if metadata is True, object {metric: metadata}, otherwise array of [metric]

## history

### history.register

in:

* N/A

out:

* `dataServerAddress: string`
* `historyExchange: string`
* `historyQueue: string`
* `config: object`

### ~~history.get_metric_list~~

Deprecated, remove

### ~~history.get_metrics~~

Deprecated, use `get_metrics`

## sink

### sink.register (sink->manager)

in:

* N/A

out:

* `dataServerAddress: string`
* `config: object`

### sink.subscribe (sink or subscriber -> manager)

in:

* `metrics: array` list of metrics / routing keys for binding a new queue
* `dataQueue: string` (optional) use if we want to add to existing queue
* `metadata: bool` (optional, default True) include metadata in response


out:

* `dataServerAddress: string`
* `dataQueue: string`
* `metrics: object or array` if metadata is True, object {metric: metadata}, otherwise array of [metric]

### sink.unsubscribe (sink -> manager)

in:

* `dataQueue: string` data queue to stop sending new messages to
* `metrics: array` list of metrics / routing keys no longer bound to the queue (should be all)
* `end: bool` (optional, default true)  send the end message

If `end==true` The manager sends a `type="end"` message after unbinding the routing keys to indicate that no more messages will arrive at this queue.

out:

* `dataServerAddress: string`
* `metrics: object` object with structure {metric: metadata}

### sink.release (sink -> manager)

in:

* `dataQueue: string` queue to be deleted

out:

* N/A

## source

### source.register (source->manager)

in:

* N/A

out:

* `dataServerAddress: string`
* `dataExchange: string`
* `config: object`

### ~~source.metrics_list~~

Deprecated, remove

### source.declare_metrics (source -> manager)

in:

* `metrics: array or object`
* If `metrics` is `array`, list of metric ids that are provided by the source
* If `metrics` is `object`, key is metric id, value is any kind of meta data

out:

* N/A

## transformer

### transformer.register (transformer -> manager)

in:

* N/A

out:

* `dataExchange: string`
* `config: object`

### transformer.subscribe (transformer -> manager)

in:

* `metrics: array` list of metrics / routing keys for subscription`
* `metadata: bool` (optional, default True) include metadata in response


out:

* `dataServerAddress: string`
* `dataQueue: string`
* `metrics: object or array` if metadata is True, object {metric: metadata}, otherwise array of [metric]

### transformer.declare_metrics (transformer -> manager)

in:

* `metrics: array or object`
* If `metrics` is `array`, list of metric ids that are provided by the source
* If `metrics` is `object`, key is metric id, value is any kind of meta data

out:

* N/A