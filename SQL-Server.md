# PosgreSQL

The PostgreSQL server is installed on sqlserver-1. Applications can access the server via port 5432 from within the system.
Clients and applications that run outside the cluster have to establish SSH tunnels.

## Use
The SQL server manages its own user accounts. Accounts will be established upon request. Usually, one account and data base per project.

- Command line client:
`$ psql -h sqlserver-1 -d DATABASE -U USER -W`
will prompt for password

- Python:
```
import os
import pandas as pd
import sqlalchemy as sa

engine = sa.create_engine('postgresql://{USER}:{PASSWORD}@sqlserver-1:5432/{DATABASE}'.format(
                              USER=os.getenv('PGUSER'),
                              PASSWORD=os.getenv('PGPASSWORD'),
                              DATABASE='my_project')
                          )

pd.read_sql('SELECT NOW()', engine)
```
Do not hard-code user credentials into your software! In particular, if you share code or check into repositories. The database credentials should be stored in local files or environment variables for the application program to load at run-time.

<!--
## Add-ons
The following add-on packages have been installed
1. TimescaleDB https://www.timescale.com
-->

## Administrator Notes
- Download repo package from https://yum.postgresql.org/repopackages.php https://download.postgresql.org/pub/repos/yum/10/redhat/rhel-7-x86_64/pgdg-centos10-10-2.noarch.rpm
- install using `yum localinstall pgdg-centos10-10-2.noarch.rpm; yum install postgresql10-server`
- Data and configuration files are stored in `/panda/pgsql` (with symbolic link `var/lib/pgsql -> /panda/pgsql`
- Run `/usr/pgsql-10/bin/postgresql-10-setup initdb` to initialize database
- Start and enable `systemctl enable postgresql-10 && systemctl start postgresql-10`
- Query server status with `systemctl status postgresql-10`
- Configure `/panda/pgsql/10/data/pg_hba.conf` to allow remote access https://blog.bigbinary.com/2016/01/23/configure-postgresql-to-allow-remote-connection.html
- Allow access through firewall
- For admin set user to "postgres" `su - postgres -c "psql"`

### Adminstrator Resources
- https://tecadmin.net/how-to-install-phppgadmin-on-centos-using-yum/
