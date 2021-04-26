RabbitMQ allows setting permissions, which administrators can use to prevent unwanted access within RabbitMQ. However, due to the design of MetricQ, permissions can mostly only be used in order to avoid clients from messing up the configuration of the cluster. Still, there is no direct way to define permissions for metrics (except for HistoryRequests).

We recommend splitting using different `vhosts` for management and data connections. In the following, it is assumed that the `vhost` is `/` and `data` for management and data, respectively.

For an overview of the available permissions, please refer to https://www.rabbitmq.com/access-control.html#authorisation.

> Note: Permissions are granted on a per-user basis, but MetricQ works on a [per-token](https://metricq.github.io/metricq-python/glossary.html#term-Token) basis. So, in theory, several clients, even different implementations, can share one RabbitMQ user. However, the permission setup becomes quite complicated, not the least because of the use of RegExp -  every permission must match a **single** RegExp.

> Note: The RegExp `^$` and `.*` denote no permission and any permission, respectively.

> Note: If you set any permission for a user regarding one vhost, RabbitMQ implicitly revokes all permissions for all vhosts that aren't listed. 

> Fun fact: Setting all permissions for a vhost to `^$` is technically different from setting no permissions at all, assuming permission for another vhost is also set.

## Permissions for all clients

Before a client performs any action, it needs to establish a management connection. This process requires a few steps, which therefore require a list of certain permissions. All of this applies exclusively to the management vhost.

1. The client needs to declare its RPC queue, requiring the `queue.declare` permission. The RPC queue is usually called `TOKEN-rpc`, where `TOKEN` is the token possibly followed by a randomly generated UUID. 
2. The client binds the RPC queue to the broadcast exchange, requiring the `queue.bind` permission. The exchange is called `metricq.broadcast`.
3. After that, the client sends an RPC message to the management exchange, requiring the `basic.publish` permission. This exchange is called `metricq.management`.

After that, the management connection is established. But, to be able to respond to discover requests, a client needs to be able to send messages to the direct exchange.

4. For this, the client needs the `basic.publish` permission on the exchange `amq.default`.

## Permissions for a Sink

A sink is comparatively simple regarding permissions. The only required permission is to read on the data queue, which is on the data vhost. The data queue is usually called `TOKEN-data`.