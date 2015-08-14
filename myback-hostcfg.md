## SYNOPSIS
myback-hostcfg [--help|-h] [--action|-a] action [--host|-h] host
[--ip|-i] IP of host [--privKey|-k] path
[--user|-u] user [--pass|-p] password [--alias|-s] alias
[--localHost|-l] local host [--localDir|-d] local directory
[--socket|-o] path

## DESCRIPTION
Utility for adding and removing backup configurations for backup clients,
primarily aimed for use with ansible

## OPTIONS
       --help|-h
                   prints help for utility

       --action|-a
                   Can be one of these:

                   add
                       adds entry to the database, if host is present but alias not, alias
                       is added to the host, if alias is present doing nothing and exiting
                       with zero code (this is to not interrupt ansible)
                       requires: host, ip, privKey, user, pass, alias, localHost, localDir, socket

                   delete
                       delete entries for host, if we specify alias as: all, it removes all
                       configurations and aliases for host, if we specify alias, it removes
                       only specified alias
                       requires: host, alias

                   list
                       lists all entries in YAML format, again because of ansible

       --host|-h
                   This is path to the directory, where backups are present

       --ip|-i
                   this is directory path where backups are downloaded

       --privKey|-k
                   path to the file with private key

       --user|u
                   mysql user with which we connect on remote host to mysql db

       --pass|p
                   mysql password for user

       --alias|-s
                   our custom alias for host

       --localHost|-l
                   this is mysql host to which we connect when performing backup on remote host

       --localDir|-d
                   this is directory on remote host, this is used by backup utilities

       --socket|-o
                   socket, path to the mysql socket on remote host

## EXAMPLES
We have host1 with two mysql instances running on ports 3307 and 3308.
We have empty configuration database.

command adds host1 to the database and also its alias configuration for
instance running on port 3307:

`myback-hostcfg -a add -h host1 -i 192.171.220.165`
`-k /home/backup/.ssh/private_key`
`-u backup -p backup1 -s host1_3307 -l localhost -d /home/backups`
`-o /var/run/mysqld/mysqld3307.sock`

as host1 is already in our database but alias for second mysql instance
running on port 3308, we add second alias configuration to database:

`myback-hostcfg -a add -h host1 -i 192.171.220.165`
`-k /home/backup/.ssh/private_key`
`-u backup -p backup2 -s host1_3308 -l localhost -d /home/backups`
`-o /var/run/mysqld/mysqld3308.sock`

command deletes configuration for alias host1_3307:

`myback-hostcfg -a delete -h host1 -s host1_3307`

command deletes all entries for host1 in database:

`myback-hostcfg -a delete -h host1 -s all`

if we run this command again, it does nothing and returns zero code, this
is because we want to use it with ansible

`myback-hostcfg -a delete -h host1 -s all`
