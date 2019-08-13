| Name                       | Features | Consumers             | Declared by | Vhost | Implemented |
|----------------------------|----------|-----------------------|-------------|-------|-------------|
| {token}-rpc                | Excl     | all agents            | self        | /     | ?           |
| {token}-data               | D, [ttl] | sink, db, transformer | manager     | /data | ?           |
| {token}-{uid}-data         | AD, Exp  | sink                  | manager     | /data | ?           |
| {token}-hreq               | D        | db                    | manager     | ?     | ?           |
| {token}-hrsp               | Excl     | history_client        | self        | ?     | ?           |
| management                 | D        | managers              | manual?     |       | ?           |
|                            |          |                       |             |       |             |