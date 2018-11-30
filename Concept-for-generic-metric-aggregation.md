MetricQ is designed as a modular kit, but for pragmatic reasons, we started to implement aggregation of metric values in several places. 

## Idea

Ideally, we would have one entity in a MetricQ installation, which responsibility it is to provide aggregated metrics for all other sinks. A sink would subscribe to an aggregated metric and thus trigger the aggregation for the raw metric in a certain sample rate.

## Extend routing keys with a metadata field

Currently, the routing key and the metric name are equivalent. To implement generic aggregation, we may want to add metadata into the routing key. Therefore, we should define the structure of the routing keys ASAP.

## Aggregation manager

We need an agent in the system, which receive aggregated metric subscriptions and can reconfigure `metricq-transformer-aggregator`s accordingly. This may or may not be part of the existing manager.

## Technical details

### What about disappearing subscribers?

Or, how can we make sure that an unsubscribe will take place, once the aggregated metric isn't needed anymore?

Franz: Enable dead letter notification on the exchange. The aggregator should then be notified when the aggregated metric will no longer be routed into at least one queue. As queues seem to be cleaned up pretty reliably, this should be fine™.