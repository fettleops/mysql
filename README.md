# mysql

A [fettle](https://fettleops.sh) package for MySQL and MariaDB on Debian,
Ubuntu, Fedora and the RHEL family: the `mysql` role installs the server
and keeps its settings, and the kinds `mysqlUser`, `mysqlDatabase` and
`mysqlGrants` keep the users, their privileges and the databases inside it.

## Using it

Name the package in your project's `fettle.hocon`, and record it with
`fettle get`:

```hocon
dependencies {
  mysql { git = "github.com/fettleops/mysql", version = "0.1.0" }
}
```

```fettle
import mysql.{mysql, mysqlDatabase, mysqlGrants, mysqlUser}

/* The app's database: the server, open to the app servers on 10.0.0.0/8,
   and the database, the user and the privileges the app uses.
   */
role appDatabase(password: secret)
  mysql(
    settings = {
      "bind-address": "0.0.0.0",
      "innodb_buffer_pool_size": "256M",
      "slow_query_log": "ON",
      "long_query_time": "0.5",
    },
  )

  mysqlDatabase "app"

  mysqlUser "app"
    host = "10.%"
    password = password

  mysqlGrants "app"
    host = "10.%"
    privileges = { "app.*": ["ALL"] }

group db
  host web1 at "203.0.113.10"

apply db as h -> appDatabase(secret.vault("secrets.vault", "appDbPassword"))
```

The first run on web1 installs the distribution's server, writes the two
settings files, starts the server and restarts it to read them, then makes
the database `app` and the user `app`, who may connect from any address
that begins with `10.` and has every privilege on that database. A run
after that changes nothing. This example is the project in `examples/web`,
which uses the package from this repository with
`mysql { path = "../.." }`; `fettle check` there checks it (its vault's
passphrase is `example`).

## The mysql role

```fettle
role mysql(server: Server? = none, settings: {string: string} = {})
```

| Parameter | Default | Meaning |
|---|---|---|
| `server` | the distribution's own | `MySQL` or `MariaDB` |
| `settings` | `{}` | Settings of the server, name to value |

`server` is needed only to choose the other server where a distribution
packages both:

| Distribution | Default | `MySQL` | `MariaDB` |
|---|---|---|---|
| Ubuntu | `MySQL` | `mysql-server` | `mariadb-server` |
| Debian | `MariaDB` | not packaged | `mariadb-server` |
| Fedora, RHEL family | `MariaDB` | `mysql-server` | `mariadb-server` |

The role does not turn one server into the other: a host that has the
package of the one that was not chosen is refused when it is planned.

On every run, in this order, the role:

1. installs the package;
2. writes `settings` to two files in the server's directory of option
   files, under `[mysqld]`, which both servers read:
   `zz-fettle-restart.cnf` holds the settings the server reads only when it
   starts (`bind_address`, `port`, `log_bin`, `innodb_log_file_size` and the
   like), and `zz-fettle.cnf` all the others. A file with no setting to
   hold is removed. The directory is `/etc/mysql/mysql.conf.d` (MySQL) or
   `/etc/mysql/mariadb.conf.d` (MariaDB) on Debian and Ubuntu, and
   `/etc/my.cnf.d` elsewhere, and the names make the two the last files
   read, so they win over the distribution's;
3. starts the service (`mysql`, `mariadb`, or `mysqld` for MySQL on Fedora
   and the RHEL family) and enables it at boot;
4. restarts the service when `zz-fettle-restart.cnf` changed, or when a
   setting was taken out of `zz-fettle.cnf`;
5. when `zz-fettle.cnf` changed, sets its settings in the running server
   with `SET GLOBAL`, with no restart;
6. on Fedora and the RHEL family with MySQL, gives the server's root
   account to the operating system's root (see
   [Administration](#administration)).

The plan says which of the two will happen. A setting that is changed in
the running server:

```
  ~ file /etc/mysql/mysql.conf.d/zz-fettle.cnf
      @@ -5 +5 @@
      -long_query_time = "0.5"
      +long_query_time = "0.25"
  > command set the changed settings in the running server  run (file /etc/m
ysql/mysql.conf.d/zz-fettle.cnf)
```

One that needs a restart:

```
  ~ file /etc/mysql/mariadb.conf.d/zz-fettle-restart.cnf
      @@ -3 +3 @@
      -bind_address = "0.0.0.0"
      +bind_address = "127.0.0.1"
  > service mariadb                                 restart (file /etc/mysql
/mariadb.conf.d/zz-fettle-restart.cnf)
```

A setting taken out of `settings` goes back to the value the server would
otherwise start with, which only a restart does, so it is planned as one,
`~ mysqlUnset … long_query_time`.

- **Names** are the server's, with `-` or `_`. A setting that is read only
  at the start by any of the supported versions restarts all of them, and
  so do the TLS settings (`ssl_*`, `tls_*`), the replication filters
  (`replicate_*`), Galera's (`wsrep_*`) and names beginning with `loose_`
  or `skip_`.
- **Values** are strings, written in double quotes. Sizes may be written
  as in an option file, `"256M"`.
- **`SET GLOBAL`** reaches the connections made after it: one already open
  keeps its session's value of a setting that has one.
- **A value the server refuses** fails the run. Refused by `SET GLOBAL`, it
  leaves the server running as it was; refused at a restart, it leaves the
  server stopped until the value is put right, and the next run starts it
  again.
- **`socket`** is written for the clients of the host (`[client]`) as well.

## The kinds

Each kind probes the server and compares exactly, so a run after an apply
plans nothing. Each waits for the server's service where the plan starts
it: a first run plans it as `(waits for service mysql to start)` and then
makes what is missing. A server that is there and does not answer stops the
resource with the client's message, rather than planning it as missing.

### mysqlUser

```fettle
mysqlUser "app"
  host = "10.%"
  password = password
  requireTls = true
```

| Field | Default | Meaning |
|---|---|---|
| title | — | The user's name |
| `host` | `"localhost"` | Where it connects from, `%` a wildcard |
| `password` | `none` | Its password, a `secret` |
| `socket` | `false` | Whether it is the local account of its name |
| `requireTls` | `false` | Whether it must connect with TLS |
| `connectionLimit` | `0` | Its connections at once; `0` is no limit |
| `present` | `true` | `false` drops the user (`DROP USER`) |

The name and `host` together are the account, so `app` from two hosts is two
resources: `mysqlUser "app"` once with each `host`.

A user has either a `password` or `socket = true`; one with neither is
refused, as the server would let anyone in as it. With `socket = true` the
operating system's account of the same name connects through the local
socket with no password (`auth_socket` in MySQL, `unix_socket` in MariaDB),
which suits a service on the same host.

**The password is compared on every run**, so a new password in the vault,
or one changed by hand on the server, is planned and set:

```
  ~ mysqlUser app host=10.%                         set password
```

The server does the comparison: it hashes the declared password with the
stored hash's own salt and answers only whether the two are the same. That
works for the plugins `caching_sha2_password` and `mysql_native_password`.
A user with a password under another plugin (`sha256_password`, `ed25519`,
`parsec`) is moved to one of these.

A new MySQL user takes the server's default plugin, which must be one of
the two, and an existing one keeps its own. `caching_sha2_password` needs
TLS, or a client that asks for the server's public key, on a connection
over TCP. MariaDB users get `mysql_native_password`.

### mysqlDatabase

```fettle
mysqlDatabase "app"
  collation = "utf8mb4_unicode_ci"
```

| Field | Default | Meaning |
|---|---|---|
| title | — | The database's name |
| `characterSet` | `"utf8mb4"` | Its default character set |
| `collation` | `none` | Its default collation; `none` leaves it as it is |
| `present` | `true` | `false` drops the database and all it holds |

A database whose character set or collation differs is altered. Both are
only what a new table takes: the tables already in it keep theirs.

### mysqlGrants

```fettle
mysqlGrants "reports"
  host = "10.%"
  privileges = {
    "app.*": ["SELECT", "SHOW VIEW"],
    "app.exports": ["SELECT", "INSERT", "UPDATE (state, sent_at)"],
    "*.*": ["PROCESS"],
  }
```

| Field | Default | Meaning |
|---|---|---|
| title | — | The user's name |
| `host` | `"localhost"` | The user's `host` |
| `privileges` | `{}` | Its privileges, by what they are on |
| `present` | `true` | `false` revokes them all |

Declare it after the `mysqlUser`. The keys are:

| Key | What the privileges are on |
|---|---|
| `*.*` | the whole server |
| `app.*` | a database |
| `app.orders` | a table |
| `PROCEDURE app.close`, `FUNCTION app.rate` | a routine |

The values are the privileges as `GRANT` names them, in either case: `ALL`,
`SELECT`, a column's `UPDATE (state)`, MySQL's dynamic privileges
(`BACKUP_ADMIN`), and `GRANT OPTION`, the right to grant them on. Write a
routine's one by one (`EXECUTE`, `ALTER ROUTINE`) rather than as `ALL`.

**The user holds exactly these.** Every privilege it has anywhere on the
server is compared: what is missing is granted, and what is over is
revoked, also on a database or a table that `privileges` does not name. So
a user has one `mysqlGrants`, with all it may do. The plan shows the
difference, `+` granted and `-` revoked:

```
  ~ mysqlGrants app host=10.%                       app\_prod.*: +ALL; app_p
rod.*: -SELECT; app_prod.t: -DELETE -SELECT (a); PROCEDURE app_prod.p: -EXEC
UTE -GRANT OPTION
```

- **`_` in a database's name means itself.** To `GRANT` it is a wildcard,
  so `app_prod.*` would reach `appXprod` too; fettle escapes it, and shows
  it as the server has it, `app\_prod.*`. A grant made by hand without the
  escape, as above, is replaced. `%` stays a wildcard: `app_%.*` is every
  database whose name begins with `app_`. With MySQL's `partial_revokes`
  on there are no wildcards, and nothing is escaped.
- **A table or a routine must exist** before anything is granted on it; the
  server refuses the grant, and the run fails, when it does not. A database
  need not.
- **Roles** granted to the user, and what they give it, are left alone.
- **Partial revokes**, MySQL's `REVOKE` on a database of a privilege held
  on `*.*`, are not kept by this kind: a user that has one stops the
  resource.

## Administration

The kinds and the role run the server's own client (`mysql`, or `mariadb`
where there is one) as root through the local socket, where the server
knows root by its operating system account. So there is no root password
to choose, store or change, and nobody but root on the host is root in the
server. The group needs `become`, or a login as root.

| Server | How it comes to be so |
|---|---|
| MySQL on Ubuntu | the package makes root with `auth_socket` |
| MariaDB, everywhere | the package makes root with `unix_socket` |
| MySQL on Fedora, RHEL family | the role sets `auth_socket` |

The packages of MySQL for Fedora and the RHEL family make root with an
empty password, which any account of the host can use. The role changes
that in the run that installs the server, as the resource `mysqlRoot root`
of the plan.

A server whose root has been given a password by hand is not reached
unless `/root/.my.cnf` holds that password.

## Removing

Set `present = false` on the resources and keep them in the order that
made them. fettle removes what is declared `present = false` after
everything else and in reverse order:

```
  - mysqlGrants app host=10.%
  - mysqlUser app host=10.%
  - mysqlDatabase app_prod
```

Dropping a user drops its privileges, and dropping a database its tables
and all they hold. The role takes no `present`: the server and its data
(`/var/lib/mysql`) stay on the host until you remove them.

## Secrets

A package reads no vault: the project passes each password to the role
that uses it, as a `secret` read from the project's vault
(`secret.vault("secrets.vault", "appDbPassword")`). The plan shows neither
the password nor its hash. On the host the password travels only on
standard input, from fettle to the shell and from the shell to the client,
so it is in no command line (`ps`) and no environment. The session keeps
its statements out of the server's general and slow query logs, whatever
those are set to record, and the binary log holds the hash. While a
statement runs, an administrator of the server can see its text in the
server's process list. An empty password is refused.

## Distributions

Tested, each from a first run to removal:

| Distribution | MySQL | MariaDB |
|---|---|---|
| Ubuntu 26.04 | 8.4 | 11.8 |
| Debian 12 | — | 10.11 |
| Rocky Linux 9 | 8.0 | 10.5 |
| Fedora 44 | 8.4 | 11.8 |

Servers older than MySQL 8.0 and MariaDB 10.5 are not supported. Other
releases of these distributions use the same package and file names; other
distributions are refused when the host is planned.

## License

ISC; see [LICENSE](LICENSE).
