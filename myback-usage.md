NAME
               myback

SYNOPSIS
               myback [--help|-h] [--action|-a] action [--dir|-d] path [--host|-h] host
                       [--type|-b] backup_type [--user|-u] database_user
                       [--pass|-s] password [--loc|-l] location_of_mysql_dir
                       [--id|-i] id_of_backup [--dbname|-n] database_name
                       [--socket|o] socket

DESCRIPTION
               Utility for backing up mysql, backups whole server, full or incremental
               backups

OPTIONS
       --help|-h
                       prints help for utility

       --action|-a
                   Can be one of these:

                   backup
                       creates local backup to the directory dir
                       requires: dir, user, password, backup_type, name of database host
                       optional: socket, optimize

                   restore
                       creates local restore to the directory loc
                       requires: dir, host, id, location, user, pass

                   list
                       lists backups on host
                       requires: host, format, user, pass
                       optional: socket

                   rmt_backup
                       initiates backup on remote host, backups remote host and transfer
                       backup on server to directory dir, insert info about backup to server database
                       requires: dir, host - host is alias for the remote host
                       (there can be several db ports on one host...), type, optimize

                   list_rmt
                       lists backups from remote hosts, which where transfered to the server
                       during rmt_backup
                       requires: format

                   restore_rmt
                       restores backup from remote hosts, stored on server to the location loc
                       from dir
                       requires: dir, host (alias), id, location

                   dump_rmt
                       dumps backup from remote hosts, stored on server to the location loc
                       from dir
                       requires: dir, host, id, location, dbname
                       optional: socket

       --dir|-d
                   This is path to the directory, where backups are present, whether remote
                   or local

       --host|-h
                   this is hostname or alias for which you want to make backup, depends
                   on the action you are executing, if you are executing remote commands
                   it means alias of host because in db records on server one host can have
                   multiple aliases, because host can have databases on multiple ports

       --type|-b
                   This is type of backups you want to execute, can be:

                   incremental
                   full

       --user|-u
                   Database user

       --pass|-s
                   Database password

       --loc|-l
                   this is directory path where restores/dumps are decompressed and restored

       --id|-i
                   every backup has uniq uuid

       --dbname|-n
                   this is valid option just for dump_rmt action, specifies which databases
                   we want to dump, supplied as comma separated list, we can specify: all,
                   for dumping all databases in one file

       --socket|-o
                   database socket

       --optimize|-z
                   this is used to determine if mysql optimize should be run before backup
                   NOTE: if you use incremental option value with optimize you will see probably
                   same size of incremental backup as full backup, this is because mysql innodb tables
                   are recreated and thus considered changed

EXAMPLES
           We have two servers host1 and host2.

           We are on the host with name host1. We are making local backup of mysql
           database. It will be written to the /backups directory. Mysql user is backup
           , password is backup, type of backup is full. Mysql database host is localhost,
           if mysql would be listinening on host1 IP, than there would be host1:

           myback -a backup -d /backups -u backup -p backup -b full -h localhost -z yes

           same, but incremental backups and we can specify socket if it is different
           than standard:

           myback -a backup -d /backups -u backup -p backup -b incremental -h localhost -o /var/run/mysqld/mysqldCUSTOM.sock -z no

           command restores local mysql backup with uuid 06ad4560-007e-11e5-973c-005056850000
           and for database host localhost to directory /restore (WARNING: it first
           removes /restore dir, it creates it again and then restores):

           myback -a restore -d /backups -h localhost -i 06ad4560-007e-11e5-973c-005056850000 -l /restore

           lists local backup in table format, needs local mysql user and password and
           mysql host:

           myback -a list -u backup -p backup -f tbl -h localhost

           we are on the host2, which acts as server for storing backups, it has database
           of hosts and their configurations which are remotely backuped - clients. One
           client can have several mysql instances running on different ports, thus
           in configurations we use for each port separate alias, e.g. in our case
           we have instance running with custom socket /var/run/mysqld/mysqldCUSTOM.sock,
           so we gave host1_CUSTOM alias to our database. This is doing full remote backup
           of remote mysql instance with alias host1_CUSTOM and stores it on backup
           server host2 in location /remote/backups. On backup server host2 for each
           remote host are created dirs in /remote/backups

           myback -a rmt_backup -d /remote/backups -h host1_CUSTOM -b full

           on host2 lists all backups of remote backup clients in list format

           myback -a list_rmt -f lst

           on host2 we are restoring backup of remote backup with uuid
           8b65d676-15c5-11e5-a6ea-0ef14e8692d9 and for backup client host1_CUSTOM
           to directory /remote/restore on backup server host2

           myback -a restore_rmt -d /remote/backups -i 8b65d676-15c5-11e5-a6ea-0ef14e8692d9 -h host1_CUSTOM -l /remote/restore

           same as above, but additionaly automatically creates dump of database
           customer_db

           myback -a dump_rmt -d /remote/backups -i 8b65d676-15c5-11e5-a6ea-0ef14e8692d9 -h host1_CUSTOM -l /remote/restore -n customer_db

           same as previous, but dumps all databases. NOTE: before doing this, mysql
           server should not be running on backups server host2, after restore, mysql
           server will be again shutdown, to be able to do dump again automatically
           (script runs its own mysql instance with configuration from remote backup client):

           myback -a dump_rmt -d /remote/backups -i 8b65d676-15c5-11e5-a6ea-0ef14e8692d9 -h host1_CUSTOM -l /remote/restore -n all

AUTHOR
           PAVOL IPOTH <pavol.ipoth@gmail.com>

COPYRIGHT
           Pavol Ipoth, ALL RIGHTS RESERVED, 2015

License
           GPLv3

