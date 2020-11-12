#
create database cm default character set utf8;
create database hive default character set utf8;
create database rman default character set utf8;
create database oozie default character set utf8;
create database hue default character set utf8;


create user 'cm'@'%' identified by 'cm@123';
create user 'hive'@'%' identified by 'hive@123';
create user 'rman'@'%' identified by 'rman@123';
create user 'oozie'@'%' identified by 'oozie@123';
create user 'hue'@'%' identified by 'hue@123';

set global validate_password.policy=0;
set global validate_password.length=0;

grant all privileges on cm.* to 'cm'@'%' identified by 'cm@123';
grant all privileges on hive.* to 'hive'@'%' identified by 'hive@123';
grant all privileges on rman.* to 'rman'@'%' identified by 'rman@123';
grant all privileges on oozie.* to 'oozie'@'%' identified by 'oozie@123';
grant all privileges on hue.* to 'hue'@'%' identified by 'hue@123';



grant all privileges on cm.* to 'cm'@'localhost' identified by "cm@123";
grant all privileges on cm.* to 'cm'@'cs001-master.sxd.com' identified by 'cm@123';

/opt/cloudera/cm/schema/scm_prepare_database.sh mysql cm cm cm@123
