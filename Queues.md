| Name                       | Features | Consumers             | Declared    | Vhost | Status      |
|----------------------------|----------|-----------------------|-------------|-------|-------------|
| {token}-rpc                | Excl     | all agents            | self        | /     | ✔ (db-hta needs metricq update) |
| {token}-data               | D, [ttl] | sink, db, transformer | manager     | /data | ?           |
| {token}-{uid}-data         | AD, Exp  | sink                  | manager     | /data | ✔           |
| {token}-hreq               | D        | db                    | manager     | ?     | ?           |
| {token}-hrsp               | Excl     | history_client        | manager     | ?     | ✔           |
| management                 | D        | managers              | manual?     |       | ✔           |
|                            |          |                       |             |       |             |