**Welcome to the yumy wiki!**


## PostgresQL installation and configuration(for MacOS)

### installation
```bash
brew install postgresql

initdb /usr/local/var/postgres

pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start

# set auto login when boot up
ln -sfv /usr/local/opt/postgresql/*.plist ~/Library/LaunchAgents
launchctl load ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist
```

### configuration:

```bash
# it'll create database based on your current user
createdb
```

we may want switch to another user like "postgres":

```bash
# enter interactive terminal
psql

CREATE USER postgres WITH PASSWORD 'password';

DROP DATABASE postgres;

CREATE DATABASE postgres OWNER postgres;

GRANT ALL PRIVILEGES ON DATABASE postgres to postgres;

ALTER ROLE postgres CREATEDB;
```

After that, we could login in database with our new role "postgres":
```bash
psql -U [user] -d [database] -h [host] -p [post]
```