# Cluster upgrade without loss of data

Consider a cluster of RabbitMQ nodes `rabbit0`, ... , `rabbitN`.
Take the following steps to upgrade the cluster *without* losing data in the currently running queues.

Steps to take:

0. **List all clients with `metricq-discover`**
1. Upgrade and restart the node that hosts *the least* amount of queues.
   Assuming this is `rabbit0`:
    1. Migrate all *durable* queues (e.g. data queues for DBs and transformers) on `rabbit0` to *one of* the remaining nodes `rabbit1`, ..., `rabbitN`:
        * set a "fake" *HA-mode policy* with only a single mirror:

            ```
            ha-mode = "nodes"
            ha-params = ["rabbit@rabbit1"]
            ```

        * wait for the policy to come into effect (monitor node mirror status)
    2. Prevent new connections to `rabbit0`:
        * set `rabbit0` into *maintainance mode*:

            ```sh
            [root@rabbit0]: rabbitmq-upgrade drain
            ```
        * wait for the host to drop all connections
    3. Take actions to upgrade `rabbit0` (stop service, `apt upgrade`/`reboot`, start service)
    4. Let `rabbit0` re-join the cluster:
        * disable *maintainance mode*:

            ```sh
            [root@rabbit0]: rabbitmq-upgrade revive
            ```

    5. Done.
2. Repeat step one for nodes `rabbit1`, ..., `rabbitN`:
    * The mirroring target should now *always* be `rabbit0`:

        ```
        ha-mode = "nodes"
        ha-params = ["rabbit@rabbit0"]
        ```

3. Remove all *HA-mode policy* set in steps 1  and 2.
4. Rebalance queues across the cluser (they are now all on `rabbit0`):
     1. set a "fake" *HA-mode policy* with all nodes:

     ```
     ha-mode = "all"
     ```

     2. wait for the policy to come into effect (monitor node mirror status)

     3. Rebalance all queues:

     ```sh
     [root@rabbit0]: rabbitmq-upgrade post_upgrade
     ```

     4. Remove "fake" *HA-mode policy*

## Related docs

[Classic Queue mirror settings](https://www.rabbitmq.com/ha.html#mirroring-arguments)

[`rabbitmq-upgrade` (8)](https://www.rabbitmq.com/rabbitmq-upgrade.8.html)

[Maintenance Mode](https://www.rabbitmq.com/upgrade.html#maintenance-mode)
