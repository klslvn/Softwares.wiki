# InfluxDB
open-source distributed time series database with no external dependencies
# MySQL
/etc/mysql/my.cnf - bind-address, server-id, log_bin<br>
/var/lib/mysql - referred in container
# Oracle
TO_CHAR (LAST_DAY (&Date, 'YYYYMMDD'), 'DD') - to get the last day

# Queries
create user ‘USER’@’%’ identified by ‘PASSWORD’;<br>
grant replication slave on *.* to ‘USER’@’%’;<br>
create database DATABASE;<br>
change master to master_host=’HOST’, master_user=’USER’, master_password=’PASSWORD’;<br>
start slave;<br>
show slave status\G;<br>
show slave hosts;<br>
show databases;<br>
use DATABASE;<br>
show tables;<br>

create table SCHEMA.TABLE (COLUMN DATATYPE(LENGTH));<br>
insert into SCHEMA.TABLE values (‘VALUE’);<br>
select * from SCHEMA.TABLE;<br>
desc TABLE; - to see the table structure<br>
delete from TABLE;<br>