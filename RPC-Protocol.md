# Commands

* Command names are in `prefix.snake_case`.
* Command parameters and return in JSON are in `lowerCamelCase`.
* The token of the sender is encoded in the `app_id` header.
* All commands use `function` attribute in JSON for the command.

## source

### source.register (source->manager)

in:

N/A

out:

* `dataServerAddress: string`
* `dataExchange: string`
* `config: dict`

### source.metrics_list

### source.declare_metrics

## db

### db.register

## transformer

### transformer.register

in:

N/A

out:

* `dataServerAddress: string`
* `dataExchange: string`
* `dataQueue: string`
* `config: dict`

### transformer...metrics?

## history

### history.register

### history.get_metric_list

## sink

### subscribe

### unsubscribe

### release