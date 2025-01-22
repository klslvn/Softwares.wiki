# MySQL
/etc/mysql/my.cnf - bind-address, server-id, log_bin<br>
/var/lib/mysql - referred in container

## Queries
create user ‘USER’@’%’ identified by ‘PASSWORD’;<BR>
grant replication slave on *.* to ‘USER’@’%’;<BR>
create database DATABASE;<BR>
change master to master_host=’HOST’, master_user=’USER’, master_password=’PASSWORD’;<BR>
start slave;<BR>
show slave status\G;<BR>
show slave hosts;

create table SCHEMA.TABLE (COLUMN DATATYPE);<BR>
insert into SCHEMA.TABLE values (‘VALUE’);<BR>
select * from SCHEMA.TABLE;


