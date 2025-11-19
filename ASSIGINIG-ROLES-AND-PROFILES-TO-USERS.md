_**HOW TO ASSIGN ROLES AND PROFILES TO USERS:**_

_**TERMINAL 1:**_

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.77                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Wed Nov 19 21:43:09 2025
[oracle@localhost ~]$ cat /etc/oratab
#



# This file is used by ORACLE utilities.  It is created by root.sh
# and updated by either Database Configuration Assistant while creating
# a database or ASM Configuration Assistant while creating ASM instance.

# A colon, ':', is used as the field terminator.  A new line terminates
# the entry.  Lines beginning with a pound sign, '#', are comments.
#
# Entries are of the form:
#   $ORACLE_SID:$ORACLE_HOME:<N|Y>:
#
# The first and second fields are the system identifier and home
# directory of the database respectively.  The third field indicates

# "N", be brought up at system boot time.
#
# Multiple entries with the same $ORACLE_SID are not allowed.
#


prod:/u01/app/oracle/product/19.0.0/dbhome_1:N
MYDB:/u01/app/oracle/product/19.0.0/dbhome_1:N


orcl:/u01/app/oracle/product/19.0.0/dbhome_1:N
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Wed Nov 19 21:44:24 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size                  8896880 bytes
Variable Size            1090519040 bytes
Database Buffers          436207616 bytes
Redo Buffers                7876608 bytes
Database mounted.
Database opened.
SQL> desc username,default_tablespace from dba_users;
SP2-0565: Illegal identifier.
SQL> dsec dba_users
SP2-0734: unknown command beginning "dsec dba_u..." - rest of line ignored.
SQL> desc dba_users
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 USERNAME                                  NOT NULL VARCHAR2(128)
 USER_ID                                   NOT NULL NUMBER
 PASSWORD                                           VARCHAR2(4000)
 ACCOUNT_STATUS                            NOT NULL VARCHAR2(32)
 LOCK_DATE                                          DATE
 EXPIRY_DATE                                        DATE
 DEFAULT_TABLESPACE                        NOT NULL VARCHAR2(30)
 TEMPORARY_TABLESPACE                      NOT NULL VARCHAR2(30)
 LOCAL_TEMP_TABLESPACE                              VARCHAR2(30)
 CREATED                                   NOT NULL DATE
 PROFILE                                   NOT NULL VARCHAR2(128)
 INITIAL_RSRC_CONSUMER_GROUP                        VARCHAR2(128)
 EXTERNAL_NAME                                      VARCHAR2(4000)
 PASSWORD_VERSIONS                                  VARCHAR2(17)
 EDITIONS_ENABLED                                   VARCHAR2(1)
 AUTHENTICATION_TYPE                                VARCHAR2(8)
 PROXY_ONLY_CONNECT                                 VARCHAR2(1)
 COMMON                                             VARCHAR2(3)
 LAST_LOGIN                                         TIMESTAMP(9) WITH TIME ZONE
 ORACLE_MAINTAINED                                  VARCHAR2(1)
 INHERITED                                          VARCHAR2(3)
 DEFAULT_COLLATION                                  VARCHAR2(100)
 IMPLICIT                                           VARCHAR2(3)
 ALL_SHARD                                          VARCHAR2(3)
 PASSWORD_CHANGE_DATE                               DATE

SQL> col USERNAME for a20
SQL> col user_id for a20
SQL> col ACCOUNT_STATUS for a20
SQL> col DEFAULT_TABLESPACE for a20
SQL> select USERNAME,user_id,ACCOUNT_STATUS,DEFAULT_TABLESPACE from dba_users;

USERNAME                USER_ID ACCOUNT_STATUS       DEFAULT_TABLESPACE
-------------------- ---------- -------------------- --------------------
SYS                  ########## OPEN                 SYSTEM
SYSTEM               ########## OPEN                 SYSTEM
XS$NULL              ########## EXPIRED & LOCKED     SYSTEM
OJVMSYS              ########## LOCKED               SYSTEM
LBACSYS              ########## LOCKED               SYSTEM
OUTLN                ########## LOCKED               SYSTEM
SYS$UMF              ########## LOCKED               SYSTEM
DBSNMP               ########## LOCKED               SYSAUX
APPQOSSYS            ########## LOCKED               SYSAUX
DBSFWUSER            ########## LOCKED               SYSAUX
GGSYS                ########## LOCKED               SYSAUX

USERNAME                USER_ID ACCOUNT_STATUS       DEFAULT_TABLESPACE
-------------------- ---------- -------------------- --------------------
ANONYMOUS            ########## EXPIRED & LOCKED     SYSAUX
HR                   ########## OPEN                 SYSAUX
CTXSYS               ########## EXPIRED & LOCKED     SYSAUX
DVSYS                ########## LOCKED               SYSAUX
DVF                  ########## LOCKED               SYSAUX
GSMADMIN_INTERNAL    ########## LOCKED               SYSAUX
MDSYS                ########## LOCKED               SYSAUX
OLAPSYS              ########## LOCKED               SYSAUX
XDB                  ########## LOCKED               SYSAUX
WMSYS                ########## LOCKED               SYSAUX
GSMCATUSER           ########## LOCKED               USERS

USERNAME                USER_ID ACCOUNT_STATUS       DEFAULT_TABLESPACE
-------------------- ---------- -------------------- --------------------
MDDATA               ########## LOCKED               USERS
SYSBACKUP            ########## LOCKED               USERS
REMOTE_SCHEDULER_AGE ########## LOCKED               USERS
NT

GSMUSER              ########## LOCKED               USERS
SYSRAC               ########## LOCKED               USERS
GSMROOTUSER          ########## LOCKED               USERS
SI_INFORMTN_SCHEMA   ########## LOCKED               USERS
AUDSYS               ########## LOCKED               USERS
DIP                  ########## LOCKED               USERS

USERNAME                USER_ID ACCOUNT_STATUS       DEFAULT_TABLESPACE
-------------------- ---------- -------------------- --------------------
ORDPLUGINS           ########## LOCKED               USERS
SYSKM                ########## LOCKED               USERS
ORDDATA              ########## LOCKED               USERS
ORACLE_OCM           ########## LOCKED               USERS
SCOTT                ########## OPEN                 USERS
SYSDG                ########## LOCKED               USERS
ORDSYS               ########## LOCKED               USERS

38 rows selected.

SQL> col user_id for 99999
SQL> /

USERNAME             USER_ID ACCOUNT_STATUS       DEFAULT_TABLESPACE
-------------------- ------- -------------------- --------------------
SYS                        0 OPEN                 SYSTEM
SYSTEM                     9 OPEN                 SYSTEM
XS$NULL               ###### EXPIRED & LOCKED     SYSTEM
OJVMSYS                   85 LOCKED               SYSTEM
LBACSYS                  101 LOCKED               SYSTEM
OUTLN                     13 LOCKED               SYSTEM
SYS$UMF                   50 LOCKED               SYSTEM
DBSNMP                    58 LOCKED               SYSAUX
APPQOSSYS                 59 LOCKED               SYSAUX
DBSFWUSER                 37 LOCKED               SYSAUX
GGSYS                     64 LOCKED               SYSAUX

USERNAME             USER_ID ACCOUNT_STATUS       DEFAULT_TABLESPACE
-------------------- ------- -------------------- --------------------
ANONYMOUS                 67 EXPIRED & LOCKED     SYSAUX
HR                       106 OPEN                 SYSAUX
CTXSYS                    87 EXPIRED & LOCKED     SYSAUX
DVSYS                 ###### LOCKED               SYSAUX
DVF                      103 LOCKED               SYSAUX
GSMADMIN_INTERNAL         22 LOCKED               SYSAUX
MDSYS                     93 LOCKED               SYSAUX
OLAPSYS                   96 LOCKED               SYSAUX
XDB                       66 LOCKED               SYSAUX
WMSYS                     76 LOCKED               SYSAUX
GSMCATUSER                63 LOCKED               USERS

USERNAME             USER_ID ACCOUNT_STATUS       DEFAULT_TABLESPACE
-------------------- ------- -------------------- --------------------
MDDATA                    99 LOCKED               USERS
SYSBACKUP             ###### LOCKED               USERS
REMOTE_SCHEDULER_AGE      36 LOCKED               USERS
NT

GSMUSER                   23 LOCKED               USERS
SYSRAC                ###### LOCKED               USERS
GSMROOTUSER               24 LOCKED               USERS
SI_INFORMTN_SCHEMA        92 LOCKED               USERS
AUDSYS                     8 LOCKED               USERS
DIP                       25 LOCKED               USERS

USERNAME             USER_ID ACCOUNT_STATUS       DEFAULT_TABLESPACE
-------------------- ------- -------------------- --------------------
ORDPLUGINS                91 LOCKED               USERS
SYSKM                 ###### LOCKED               USERS
ORDDATA                   90 LOCKED               USERS
ORACLE_OCM                41 LOCKED               USERS
SCOTT                    107 OPEN                 USERS
SYSDG                 ###### LOCKED               USERS
ORDSYS                    89 LOCKED               USERS

38 rows selected.

SQL> create user anirban identified by oracle;

User created.

SQL> show user
USER is "SYS"
SQL> create role support;

Role created.

SQL> grant create session,connect,create table,create view,create materialized view,create synonym to support;

Grant succeeded.

SQL> grant select,insert,update,delete on scott.emp to support;

Grant succeeded.

SQL> grant select,insert,update,delete on scott.dept to support;

Grant succeeded.

SQL> grant select,insert,update,delete on hr.employees to support;

Grant succeeded.

SQL> grant select,insert,update,delete on hr.departments to support;

Grant succeeded.

SQL> grant support to anirban;

Grant succeeded.

SQL> desc role_role_privs
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 ROLE                                               VARCHAR2(128)
 GRANTED_ROLE                                       VARCHAR2(128)
 ADMIN_OPTION                                       VARCHAR2(3)
 COMMON                                             VARCHAR2(3)
 INHERITED                                          VARCHAR2(3)

SQL> col ROLE for a20
SQL> col GRANTED_ROLE for a20
SQL> col ADMIN_OPTION for a20
SQL> select ROLE,GRANTED_ROLE,ADMIN_OPTION from role_role_privs where role like 'SUPPORT';

ROLE                 GRANTED_ROLE         ADMIN_OPTION
-------------------- -------------------- --------------------
SUPPORT              CONNECT              NO

SQL> desc dba_role_privs
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 GRANTEE                                            VARCHAR2(128)
 GRANTED_ROLE                                       VARCHAR2(128)
 ADMIN_OPTION                                       VARCHAR2(3)
 DELEGATE_OPTION                                    VARCHAR2(3)
 DEFAULT_ROLE                                       VARCHAR2(3)
 COMMON                                             VARCHAR2(3)
 INHERITED                                          VARCHAR2(3)

SQL> col GRANTEE for a20
SQL> col GRANTED_ROLE for a20
SQL> col ADMIN_OPTION for a20
SQL> col DEFAULT_ROLE for a20
SQL> select GRANTEE,GRANTED_ROLE,ADMIN_OPTION,DEFAULT_ROLE from dba_role_privs where grantee like 'ANIRBAN';

GRANTEE              GRANTED_ROLE         ADMIN_OPTION
-------------------- -------------------- --------------------
DEFAULT_ROLE
--------------------
ANIRBAN              SUPPORT              NO
YES


SQL> SET LINE 300 PAGES 300
SQL> /

GRANTEE              GRANTED_ROLE         ADMIN_OPTION         DEFAULT_ROLE
-------------------- -------------------- -------------------- --------------------
ANIRBAN              SUPPORT              NO                   YES

SQL> create public synonym depts for hr.departments;

Synonym created.

SQL> conn anirban/oracle
Connected.
SQL> select * from depts;

DEPARTMENT_ID DEPARTMENT_NAME                MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
           10 Administration                        200        1700
           20 Marketing                             201        1800
           30 Purchasing                            114        1700
           40 Human Resources                       203        2400
           50 Shipping                              121        1500
           60 IT                                    103        1400
           70 Public Relations                      204        2700
           80 Sales                                 145        2500
           90 Executive                             100        1700
          100 Finance                               108        1700
          110 Accounting                            205        1700
          120 Treasury                                         1700
          130 Corporate Tax                                    1700
          140 Control And Credit                               1700
          150 Shareholder Services                             1700
          160 Benefits                                         1700
          170 Manufacturing                                    1700
          180 Construction                                     1700
          190 Contracting                                      1700
          200 Operations                                       1700
          210 IT Support                                       1700
          220 NOC                                              1700
          230 IT Helpdesk                                      1700
          240 Government Sales                                 1700
          250 Retail Sales                                     1700
          260 Recruiting                                       1700
          270 Payroll                                          1700

27 rows selected.

SQL> insert into hr.departments(department_id,department_name,manager_id,location_id) values (280,'IT CONSULTA             TION',110,1700);

1 row created.

SQL> COMMIT;

Commit complete.

SQL> select * from depts;

DEPARTMENT_ID DEPARTMENT_NAME                MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
           10 Administration                        200        1700
           20 Marketing                             201        1800
           30 Purchasing                            114        1700
           40 Human Resources                       203        2400
           50 Shipping                              121        1500
           60 IT                                    103        1400
           70 Public Relations                      204        2700
           80 Sales                                 145        2500
           90 Executive                             100        1700
          100 Finance                               108        1700
          110 Accounting                            205        1700
          120 Treasury                                         1700
          130 Corporate Tax                                    1700
          140 Control And Credit                               1700
          150 Shareholder Services                             1700
          160 Benefits                                         1700
          170 Manufacturing                                    1700
          180 Construction                                     1700
          190 Contracting                                      1700
          200 Operations                                       1700
          210 IT Support                                       1700
          220 NOC                                              1700
          230 IT Helpdesk                                      1700
          240 Government Sales                                 1700
          250 Retail Sales                                     1700
          260 Recruiting                                       1700
          270 Payroll                                          1700
          280 IT CONSULTATION                       110        1700

28 rows selected.

SQL> select * from depts order by department_id;

DEPARTMENT_ID DEPARTMENT_NAME                MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
           10 Administration                        200        1700
           20 Marketing                             201        1800
           30 Purchasing                            114        1700
           40 Human Resources                       203        2400
           50 Shipping                              121        1500
           60 IT                                    103        1400
           70 Public Relations                      204        2700
           80 Sales                                 145        2500
           90 Executive                             100        1700
          100 Finance                               108        1700
          110 Accounting                            205        1700
          120 Treasury                                         1700
          130 Corporate Tax                                    1700
          140 Control And Credit                               1700
          150 Shareholder Services                             1700
          160 Benefits                                         1700
          170 Manufacturing                                    1700
          180 Construction                                     1700
          190 Contracting                                      1700
          200 Operations                                       1700
          210 IT Support                                       1700
          220 NOC                                              1700
          230 IT Helpdesk                                      1700
          240 Government Sales                                 1700
          250 Retail Sales                                     1700
          260 Recruiting                                       1700
          270 Payroll                                          1700
          280 IT CONSULTATION                       110        1700

28 rows selected.

SQL> conn / as sysdba
Connected.
SQL> desc dba_synonyms
 Name                                                                                                                            Null?     Type
 -------------------------------------------------------------------------------------------------------------             ---------------------------------------------------------------- -------- ------------------------------------             --------------------------------------------------------------------------------
 OWNER                                                                                                                           NOT NULL VARCHAR2(128)
 SYNONYM_NAME                                                                                                                    NOT NULL VARCHAR2(128)
 TABLE_OWNER                                                                                                 V             ARCHAR2(128)
 TABLE_NAME                                                                                                                      NOT NULL VARCHAR2(128)
 DB_LINK                                                                                                     V             ARCHAR2(128)
 ORIGIN_CON_ID                                                                                               N             UMBER

SQL> col OWNER for a20
SQL> col SYNONYM_NAME for a20
SQL> col TABLE_OWNER for a20
SQL> col TABLE_NAME for a20
SQL> select OWNER,SYNONYM_NAME,TABLE_OWNER,TABLE_NAME from dba_synonyms where SYNONYM_NAME like 'DEPTS';

OWNER                SYNONYM_NAME         TABLE_OWNER          TABLE_NAME
-------------------- -------------------- -------------------- --------------------
PUBLIC               DEPTS                HR                   DEPARTMENTS

SQL> select OWNER,SYNONYM_NAME,TABLE_OWNER,TABLE_NAME from dba_synonyms where table_name like 'DEPARTMENTS'
  2  and table_owner like 'HR';

OWNER                SYNONYM_NAME         TABLE_OWNER          TABLE_NAME
-------------------- -------------------- -------------------- --------------------
PUBLIC               DEPTS                HR                   DEPARTMENTS

SQL> desc dba_tablespace
ERROR:
ORA-04043: object dba_tablespace does not exist


SQL> desc dba_tablespaces;
 Name                                                                                                                            Null?     Type
 -------------------------------------------------------------------------------------------------------------             ---------------------------------------------------------------- -------- ------------------------------------             --------------------------------------------------------------------------------
 TABLESPACE_NAME                                                                                                                 NOT NULL VARCHAR2(30)
 BLOCK_SIZE                                                                                                                      NOT NULL NUMBER
 INITIAL_EXTENT                                                                                              N             UMBER
 NEXT_EXTENT                                                                                                 N             UMBER
 MIN_EXTENTS                                                                                                                     NOT NULL NUMBER
 MAX_EXTENTS                                                                                                 N             UMBER
 MAX_SIZE                                                                                                    N             UMBER
 PCT_INCREASE                                                                                                N             UMBER
 MIN_EXTLEN                                                                                                  N             UMBER
 STATUS                                                                                                      V             ARCHAR2(9)
 CONTENTS                                                                                                    V             ARCHAR2(21)
 LOGGING                                                                                                     V             ARCHAR2(9)
 FORCE_LOGGING                                                                                               V             ARCHAR2(3)
 EXTENT_MANAGEMENT                                                                                           V             ARCHAR2(10)
 ALLOCATION_TYPE                                                                                             V             ARCHAR2(9)
 PLUGGED_IN                                                                                                  V             ARCHAR2(3)
 SEGMENT_SPACE_MANAGEMENT                                                                                    V             ARCHAR2(6)
 DEF_TAB_COMPRESSION                                                                                         V             ARCHAR2(8)
 RETENTION                                                                                                   V             ARCHAR2(11)
 BIGFILE                                                                                                     V             ARCHAR2(3)
 PREDICATE_EVALUATION                                                                                        V             ARCHAR2(7)
 ENCRYPTED                                                                                                   V             ARCHAR2(3)
 COMPRESS_FOR                                                                                                V             ARCHAR2(30)
 DEF_INMEMORY                                                                                                V             ARCHAR2(8)
 DEF_INMEMORY_PRIORITY                                                                                       V             ARCHAR2(8)
 DEF_INMEMORY_DISTRIBUTE                                                                                     V             ARCHAR2(15)
 DEF_INMEMORY_COMPRESSION                                                                                    V             ARCHAR2(17)
 DEF_INMEMORY_DUPLICATE                                                                                      V             ARCHAR2(13)
 SHARED                                                                                                      V             ARCHAR2(13)
 DEF_INDEX_COMPRESSION                                                                                       V             ARCHAR2(8)
 INDEX_COMPRESS_FOR                                                                                          V             ARCHAR2(13)
 DEF_CELLMEMORY                                                                                              V             ARCHAR2(14)
 DEF_INMEMORY_SERVICE                                                                                        V             ARCHAR2(12)
 DEF_INMEMORY_SERVICE_NAME                                                                                   V             ARCHAR2(1000)
 LOST_WRITE_PROTECT                                                                                          V             ARCHAR2(7)
 CHUNK_TABLESPACE                                                                                            V             ARCHAR2(1)

SQL> col TABLESPACE_NAME for a20
SQL> select TABLESPACE_NAME from dba_tablespaces;

TABLESPACE_NAME
--------------------
SYSTEM
SYSAUX
UNDOTBS1
TEMP
USERS
DEV
AVINAB
UDOY

8 rows selected.

SQL> create tablespace ajay datafile '/u01/app/oracle/oradata/PROD/ajay01.dbf' size 20M;

Tablespace created.

SQL> select ts#,name,bigfile from v$tablespace;

       TS# NAME                           BIG
---------- ------------------------------ ---
         1 SYSAUX                         NO
         0 SYSTEM                         NO
         2 UNDOTBS1                       NO
         4 USERS                          NO
         3 TEMP                           NO
         6 DEV                            NO
         7 AVINAB                         NO
         8 UDOY                           NO
         9 AJAY                           NO

9 rows selected.

SQL> alter tablespace ajay add datafile '/u01/app/oracle/oradata/PROD/ajay02.dbf' size 20M autoextend on next 5M maxsize
  2  unlimited;

Tablespace altered.

SQL> select file_id,file_name,tablespace_name,bytes/1024/1024 "Size in MB" from dba_data_files;

   FILE_ID
----------
FILE_NAME
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
TABLESPACE_NAME      Size in MB
-------------------- ----------
         1
/u01/app/oracle/oradata/PROD/system01.dbf
SYSTEM                      910

         3
/u01/app/oracle/oradata/PROD/sysaux01.dbf
SYSAUX                      600

         5
/u01/app/oracle/oradata/PROD/dev01.dbf
DEV                          30

         7
/u01/app/oracle/oradata/PROD/users01.dbf
USERS                         5

         2
/u01/app/oracle/oradata/PROD/dev02.dbf
DEV                          20

         4
/u01/app/oracle/oradata/PROD/undotbs01.dbf
UNDOTBS1                    340

         8
/u01/app/oracle/oradata/PROD/avinab01.dbf
AVINAB                       30

         9
/u01/app/oracle/oradata/PROD/avinab02.dbf
AVINAB                       20

        10
/u01/app/oracle/oradata/PROD/udoy01.dbf
UDOY                         30

        11
/u01/app/oracle/oradata/PROD/udoy02.dbf
UDOY                         30

        12
/u01/app/oracle/oradata/PROD/users02.dbf
USERS                        10

        13
/u01/app/oracle/oradata/PROD/udoy03.dbf
UDOY                         20

        14
/u01/app/oracle/oradata/PROD/dev03.dbf
DEV                          20

        15
/u01/app/oracle/oradata/PROD/avinab03.dbf
AVINAB                       20

        16
/u01/app/oracle/oradata/PROD/ajay01.dbf
AJAY                         20

        17
/u01/app/oracle/oradata/PROD/ajay02.dbf
AJAY                         20


16 rows selected.

SQL> set line 200
SQL> set pages 200
SQL> /

   FILE_ID
----------
FILE_NAME
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
TABLESPACE_NAME      Size in MB
-------------------- ----------
         1
/u01/app/oracle/oradata/PROD/system01.dbf
SYSTEM                      910

         3
/u01/app/oracle/oradata/PROD/sysaux01.dbf
SYSAUX                      600

         5
/u01/app/oracle/oradata/PROD/dev01.dbf
DEV                          30

         7
/u01/app/oracle/oradata/PROD/users01.dbf
USERS                         5

         2
/u01/app/oracle/oradata/PROD/dev02.dbf
DEV                          20

         4
/u01/app/oracle/oradata/PROD/undotbs01.dbf
UNDOTBS1                    340

         8
/u01/app/oracle/oradata/PROD/avinab01.dbf
AVINAB                       30

         9
/u01/app/oracle/oradata/PROD/avinab02.dbf
AVINAB                       20

        10
/u01/app/oracle/oradata/PROD/udoy01.dbf
UDOY                         30

        11
/u01/app/oracle/oradata/PROD/udoy02.dbf
UDOY                         30

        12
/u01/app/oracle/oradata/PROD/users02.dbf
USERS                        10

        13
/u01/app/oracle/oradata/PROD/udoy03.dbf
UDOY                         20

        14
/u01/app/oracle/oradata/PROD/dev03.dbf
DEV                          20

        15
/u01/app/oracle/oradata/PROD/avinab03.dbf
AVINAB                       20

        16
/u01/app/oracle/oradata/PROD/ajay01.dbf
AJAY                         20

        17
/u01/app/oracle/oradata/PROD/ajay02.dbf
AJAY                         20


16 rows selected.

SQL> col file_id for 9999
SQL> col file_name for a20
SQL> col "Size in MB" for 9999
SQL> /

FILE_ID FILE_NAME            TABLESPACE_NAME      Size in MB
------- -------------------- -------------------- ----------
      1 /u01/app/oracle/orad SYSTEM                      910
        ata/PROD/system01.db
        f

      3 /u01/app/oracle/orad SYSAUX                      600
        ata/PROD/sysaux01.db
        f

      5 /u01/app/oracle/orad DEV                          30
        ata/PROD/dev01.dbf

      7 /u01/app/oracle/orad USERS                         5
        ata/PROD/users01.dbf

      2 /u01/app/oracle/orad DEV                          20
        ata/PROD/dev02.dbf

      4 /u01/app/oracle/orad UNDOTBS1                    340
        ata/PROD/undotbs01.d
        bf

      8 /u01/app/oracle/orad AVINAB                       30
        ata/PROD/avinab01.db
        f

      9 /u01/app/oracle/orad AVINAB                       20
        ata/PROD/avinab02.db
        f

     10 /u01/app/oracle/orad UDOY                         30
        ata/PROD/udoy01.dbf

     11 /u01/app/oracle/orad UDOY                         30
        ata/PROD/udoy02.dbf

     12 /u01/app/oracle/orad USERS                        10
        ata/PROD/users02.dbf

     13 /u01/app/oracle/orad UDOY                         20
        ata/PROD/udoy03.dbf

     14 /u01/app/oracle/orad DEV                          20
        ata/PROD/dev03.dbf

     15 /u01/app/oracle/orad AVINAB                       20
        ata/PROD/avinab03.db
        f

     16 /u01/app/oracle/orad AJAY                         20
        ata/PROD/ajay01.dbf

     17 /u01/app/oracle/orad AJAY                         20
        ata/PROD/ajay02.dbf


16 rows selected.

SQL> select ' grant ' || privilege || ' to anirban; ' from dba_sys_privs where grantee like 'HR';

'GRANT'||PRIVILEGE||'TOANIRBAN;'
------------------------------------------------------------
 grant UNLIMITED TABLESPACE to anirban;
 grant ALTER SESSION to anirban;
 grant CREATE SESSION to anirban;
 grant CREATE SYNONYM to anirban;
 grant CREATE DATABASE LINK to anirban;
 grant CREATE SEQUENCE to anirban;
 grant CREATE VIEW to anirban;

7 rows selected.

SQL> spool /home/oracle/grant.sql
SQL> select ' grant ' || privilege || ' to anirban; ' from dba_sys_privs where grantee like 'HR';

'GRANT'||PRIVILEGE||'TOANIRBAN;'
------------------------------------------------------------
 grant UNLIMITED TABLESPACE to anirban;
 grant ALTER SESSION to anirban;
 grant CREATE SESSION to anirban;
 grant CREATE SYNONYM to anirban;
 grant CREATE DATABASE LINK to anirban;
 grant CREATE SEQUENCE to anirban;
 grant CREATE VIEW to anirban;

7 rows selected.

SQL> spool off
SQL> select ' grant ' || privilege || ' on ' || owner || ' . ' || table_name || ' to anirban; ' from dba_tab_privs where
  2  owner like 'HR';

'GRANT'||PRIVILEGE||'ON'||OWNER||'.'||TABLE_NAME||'TOANIRBAN;'
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 grant DELETE on HR . DEPARTMENTS to anirban;
 grant DELETE on HR . EMPLOYEES to anirban;
 grant INSERT on HR . DEPARTMENTS to anirban;
 grant INSERT on HR . EMPLOYEES to anirban;
 grant SELECT on HR . DEPARTMENTS to anirban;
 grant SELECT on HR . EMPLOYEES to anirban;
 grant UPDATE on HR . DEPARTMENTS to anirban;
 grant UPDATE on HR . EMPLOYEES to anirban;

8 rows selected.

SQL> select ' grant ' || granted_role || ' to anirban; ' from dba_role_privs where grantee like 'HR';

'GRANT'||GRANTED_ROLE||'TOANIRBAN;'
----------------------------------------------------------------------------------------------------------------------------------------------------
 grant RESOURCE to anirban;

SQL> @/home/oracle/grant.sql
SQL>  set feedback on
SQL>
SQL>  select grantee,owner,table_name,privilege from dba_tab_privs where grantee like 'ANIRBAN';

GRANTEE              OWNER                TABLE_NAME           PRIVILEGE
-------------------- -------------------- -------------------- ----------------------------------------
ANIRBAN              HR                   DEPARTMENTS          DELETE
ANIRBAN              HR                   EMPLOYEES            DELETE
ANIRBAN              HR                   DEPARTMENTS          INSERT
ANIRBAN              HR                   EMPLOYEES            INSERT
ANIRBAN              HR                   DEPARTMENTS          SELECT
ANIRBAN              HR                   EMPLOYEES            SELECT
ANIRBAN              HR                   DEPARTMENTS          UPDATE
ANIRBAN              HR                   EMPLOYEES            UPDATE

8 rows selected.

SQL>
SQL>
SQL>
SQL>
SQL>
SQL>
SQL>
SQL>
SQL>
SQL> select username for dba_users;
select username for dba_users
                *
ERROR at line 1:
ORA-00923: FROM keyword not found where expected


SQL> select username from dba_users;

USERNAME
--------------------
SYS
SYSTEM
XS$NULL
OJVMSYS
LBACSYS
OUTLN
SYS$UMF
DBSNMP
APPQOSSYS
DBSFWUSER
GGSYS
ANONYMOUS
HR
CTXSYS
DVSYS
DVF
GSMADMIN_INTERNAL
MDSYS
OLAPSYS
XDB
WMSYS
GSMCATUSER
MDDATA
SYSBACKUP
REMOTE_SCHEDULER_AGE
NT

GSMUSER
SYSRAC
GSMROOTUSER
SI_INFORMTN_SCHEMA
AUDSYS
DIP
ORDPLUGINS
ANIRBAN
SYSKM
ORDDATA
ORACLE_OCM
SCOTT
SYSDG
ORDSYS

39 rows selected.

SQL> create user bhisma identified by oracle;

User created.

SQL> spool /home/oracle/test.sql
SQL> select ' grant ' || privilege || ' to bhisma; ' from dba_sys_privs where grantee like 'ANIRBAN';

'GRANT'||PRIVILEGE||'TOBHISMA;'
-----------------------------------------------------------
 grant CREATE DATABASE LINK to bhisma;
 grant CREATE VIEW to bhisma;
 grant CREATE SESSION to bhisma;
 grant CREATE SYNONYM to bhisma;
 grant ALTER SESSION to bhisma;
 grant CREATE SEQUENCE to bhisma;
 grant UNLIMITED TABLESPACE to bhisma;

7 rows selected.

SQL> spool off
SQL> select ' grant ' || privilege || ' on ' || owner || ' . ' || table_name || ' to bhisma; ' from dba_tab_privs where
  2  grantee like 'ANIRBAN';

'GRANT'||PRIVILEGE||'ON'||OWNER||'.'||TABLE_NAME||'TOBHISMA;'
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 grant DELETE on HR . DEPARTMENTS to bhisma;
 grant DELETE on HR . EMPLOYEES to bhisma;
 grant INSERT on HR . DEPARTMENTS to bhisma;
 grant INSERT on HR . EMPLOYEES to bhisma;
 grant SELECT on HR . DEPARTMENTS to bhisma;
 grant SELECT on HR . EMPLOYEES to bhisma;
 grant UPDATE on HR . DEPARTMENTS to bhisma;
 grant UPDATE on HR . EMPLOYEES to bhisma;

8 rows selected.

SQL> select ' grant ' || granted_role || ' to bhisma; ' from dba_role_privs where grantee like 'ANIRBAN';

'GRANT'||GRANTED_ROLE||'TOBHISMA;'
---------------------------------------------------------------------------------------------------------------------------------------------------
 grant RESOURCE to bhisma;
 grant SUPPORT to bhisma;

2 rows selected.

SQL> @/home/oracle/test.sql
SQL>  set echo off
SQL>
SQL> @/home/oracle/test.sql
SQL> show user
USER is "SYS"
SQL> spool /home/oracle/grants.sql
SQL> select ' grant ' || privilege || ' to bhisma; ' from dba_sys_privs where grantee like 'HR';

 grant UNLIMITED TABLESPACE to bhisma;
 grant ALTER SESSION to bhisma;
 grant CREATE SESSION to bhisma;
 grant CREATE SYNONYM to bhisma;
 grant CREATE DATABASE LINK to bhisma;
 grant CREATE SEQUENCE to bhisma;
 grant CREATE VIEW to bhisma;
SQL> spool off
SQL> set feedback on
SQL> select ' grant ' || privilege || ' on ' || owner || ' . ' || table_name || ' to bhisma; ' from dba_tab_privs where
  2  grantee like 'HR';

 grant EXECUTE on SYS . DBMS_STATS to bhisma;

1 row selected.

SQL> select ' grant ' || privilege || ' on ' || owner || ' . ' || table_name || ' to bhisma; ' from dba_tab_privs where
  2  owner like 'HR';

 grant DELETE on HR . DEPARTMENTS to bhisma;
 grant DELETE on HR . EMPLOYEES to bhisma;
 grant INSERT on HR . DEPARTMENTS to bhisma;
 grant INSERT on HR . EMPLOYEES to bhisma;
 grant SELECT on HR . DEPARTMENTS to bhisma;
 grant SELECT on HR . EMPLOYEES to bhisma;
 grant UPDATE on HR . DEPARTMENTS to bhisma;
 grant UPDATE on HR . EMPLOYEES to bhisma;
 grant DELETE on HR . DEPARTMENTS to bhisma;
 grant DELETE on HR . EMPLOYEES to bhisma;
 grant INSERT on HR . DEPARTMENTS to bhisma;
 grant INSERT on HR . EMPLOYEES to bhisma;
 grant SELECT on HR . DEPARTMENTS to bhisma;
 grant SELECT on HR . EMPLOYEES to bhisma;
 grant UPDATE on HR . DEPARTMENTS to bhisma;
 grant UPDATE on HR . EMPLOYEES to bhisma;
 grant DELETE on HR . DEPARTMENTS to bhisma;
 grant DELETE on HR . EMPLOYEES to bhisma;
 grant INSERT on HR . DEPARTMENTS to bhisma;
 grant INSERT on HR . EMPLOYEES to bhisma;
 grant SELECT on HR . DEPARTMENTS to bhisma;
 grant SELECT on HR . EMPLOYEES to bhisma;
 grant UPDATE on HR . DEPARTMENTS to bhisma;
 grant UPDATE on HR . EMPLOYEES to bhisma;

24 rows selected.

SQL> select ' grant ' || granted_role || ' to bhisma; ' from dba_role_privs where grantee like 'HR';

 grant RESOURCE to bhisma;

1 row selected.

SQL> @/home/oracle/grants.sql
SQL>
SQL> select grantee,owner,table_name,privliege from dba_tab_privs where grantee like 'BHISMA';
select grantee,owner,table_name,privliege from dba_tab_privs where grantee like 'BHISMA'
                                *
ERROR at line 1:
ORA-00904: "PRIVLIEGE": invalid identifier


SQL>
SQL>
SQL>
SQL>
SQL>
SQL>
SQL>
SQL>
SQL>
SQL>
SQL> @/home/oracle/grants.sql
SQL> set echo off
SQL>
SQL> select grantee,owner,table_name,privilege from dba_tab_privs where grantee like 'BHISMA';

GRANTEE              OWNER                TABLE_NAME           PRIVILEGE
-------------------- -------------------- -------------------- ----------------------------------------
BHISMA               HR                   DEPARTMENTS          DELETE
BHISMA               HR                   EMPLOYEES            DELETE
BHISMA               HR                   DEPARTMENTS          INSERT
BHISMA               HR                   EMPLOYEES            INSERT
BHISMA               HR                   DEPARTMENTS          SELECT
BHISMA               HR                   EMPLOYEES            SELECT
BHISMA               HR                   DEPARTMENTS          UPDATE
BHISMA               HR                   EMPLOYEES            UPDATE

8 rows selected.

SQL>
SQL>
SQL>
SQL>
SQL>
SQL>
SQL>
SQL>
SQL>
SQL>
SQL> @/home/oracle/bhisma.sql
SQL>
SQL>  grant UNLIMITED TABLESPACE to bhisma;

Grant succeeded.

SQL>  grant ALTER SESSION to bhisma;

Grant succeeded.

SQL>  grant CREATE SESSION to bhisma;

Grant succeeded.

SQL>  grant CREATE SYNONYM to bhisma;

Grant succeeded.

SQL>  grant CREATE DATABASE LINK to bhisma;

Grant succeeded.

SQL>  grant CREATE SEQUENCE to bhisma;

Grant succeeded.

SQL>  grant CREATE VIEW to bhisma;

Grant succeeded.

SQL>
SQL>  grant DELETE on HR . EMPLOYEES to bhisma;

Grant succeeded.

SQL>  grant INSERT on HR . EMPLOYEES to bhisma;

Grant succeeded.

SQL>  grant SELECT on HR . EMPLOYEES to bhisma;

Grant succeeded.

SQL>  grant UPDATE on HR . EMPLOYEES to bhisma;

Grant succeeded.

SQL>  grant DELETE on HR . DEPARTMENTS to bhisma;

Grant succeeded.

SQL>  grant INSERT on HR . DEPARTMENTS to bhisma;

Grant succeeded.

SQL>  grant SELECT on HR . DEPARTMENTS to bhisma;

Grant succeeded.

SQL>  grant UPDATE on HR . DEPARTMENTS to bhisma;

Grant succeeded.

SQL>  grant DELETE on HR . DEPARTMENTS to bhisma;

Grant succeeded.

SQL>  grant DELETE on HR . EMPLOYEES to bhisma;

Grant succeeded.

SQL>  grant INSERT on HR . DEPARTMENTS to bhisma;

Grant succeeded.

SQL>  grant INSERT on HR . EMPLOYEES to bhisma;

Grant succeeded.

SQL>  grant SELECT on HR . DEPARTMENTS to bhisma;

Grant succeeded.

SQL>  grant SELECT on HR . EMPLOYEES to bhisma;

Grant succeeded.

SQL>  grant UPDATE on HR . DEPARTMENTS to bhisma;

Grant succeeded.

SQL>  grant UPDATE on HR . EMPLOYEES to bhisma;

Grant succeeded.

SQL>  grant DELETE on HR . DEPARTMENTS to bhisma;

Grant succeeded.

SQL>  grant DELETE on HR . EMPLOYEES to bhisma;

Grant succeeded.

SQL>  grant INSERT on HR . DEPARTMENTS to bhisma;

Grant succeeded.

SQL>  grant INSERT on HR . EMPLOYEES to bhisma;

Grant succeeded.

SQL>  grant SELECT on HR . DEPARTMENTS to bhisma;

Grant succeeded.

SQL>  grant SELECT on HR . EMPLOYEES to bhisma;

Grant succeeded.

SQL>  grant UPDATE on HR . DEPARTMENTS to bhisma;

Grant succeeded.

SQL>  grant UPDATE on HR . EMPLOYEES to bhisma;

Grant succeeded.

SQL>
SQL>  grant RESOURCE to bhisma;

Grant succeeded.

SQL> desc dba_profiles
 Name                                                                                                              Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 PROFILE                                                                                                           NOT NULL VARCHAR2(128)
 RESOURCE_NAME                                                                                                     NOT NULL VARCHAR2(32)
 RESOURCE_TYPE                                                                                                              VARCHAR2(8)
 LIMIT                                                                                                                      VARCHAR2(128)
 COMMON                                                                                                                     VARCHAR2(3)
 INHERITED                                                                                                                  VARCHAR2(3)
 IMPLICIT                                                                                                                   VARCHAR2(3)

SQL> col PROFILE for a20
SQL> col RESOURCE_NAME for a20
SQL> col LIMIT for a20
SQL> select PROFILE,RESOURCE_NAME,LIMIT from dba_profiles where profile like 'DEFAULT';

PROFILE              RESOURCE_NAME        LIMIT
-------------------- -------------------- --------------------
DEFAULT              COMPOSITE_LIMIT      UNLIMITED
DEFAULT              SESSIONS_PER_USER    UNLIMITED
DEFAULT              CPU_PER_SESSION      UNLIMITED
DEFAULT              CPU_PER_CALL         UNLIMITED
DEFAULT              LOGICAL_READS_PER_SE UNLIMITED
                     SSION

DEFAULT              LOGICAL_READS_PER_CA UNLIMITED
                     LL

DEFAULT              IDLE_TIME            UNLIMITED
DEFAULT              CONNECT_TIME         UNLIMITED
DEFAULT              PRIVATE_SGA          UNLIMITED
DEFAULT              FAILED_LOGIN_ATTEMPT 10
                     S

DEFAULT              PASSWORD_LIFE_TIME   180
DEFAULT              PASSWORD_REUSE_TIME  UNLIMITED
DEFAULT              PASSWORD_REUSE_MAX   UNLIMITED
DEFAULT              PASSWORD_VERIFY_FUNC NULL
                     TION

DEFAULT              PASSWORD_LOCK_TIME   1
DEFAULT              PASSWORD_GRACE_TIME  7
DEFAULT              INACTIVE_ACCOUNT_TIM UNLIMITED
                     E


17 rows selected.

SQL> select username,profile from dba_users;

USERNAME             PROFILE
-------------------- --------------------
SYS                  DEFAULT
SYSTEM               DEFAULT
XS$NULL              DEFAULT
OJVMSYS              DEFAULT
LBACSYS              DEFAULT
OUTLN                DEFAULT
SYS$UMF              DEFAULT
DBSNMP               DEFAULT
APPQOSSYS            DEFAULT
DBSFWUSER            DEFAULT
GGSYS                DEFAULT
ANONYMOUS            DEFAULT
HR                   DEFAULT
CTXSYS               DEFAULT
DVSYS                DEFAULT
DVF                  DEFAULT
GSMADMIN_INTERNAL    DEFAULT
MDSYS                DEFAULT
OLAPSYS              DEFAULT
XDB                  DEFAULT
WMSYS                DEFAULT
GSMCATUSER           DEFAULT
MDDATA               DEFAULT
SYSBACKUP            DEFAULT
REMOTE_SCHEDULER_AGE DEFAULT
NT

GSMUSER              DEFAULT
SYSRAC               DEFAULT
GSMROOTUSER          DEFAULT
SI_INFORMTN_SCHEMA   DEFAULT
AUDSYS               DEFAULT
DIP                  DEFAULT
ORDPLUGINS           DEFAULT
ANIRBAN              DEFAULT
BHISMA               DEFAULT
SYSKM                DEFAULT
ORDDATA              DEFAULT
ORACLE_OCM           DEFAULT
SCOTT                DEFAULT
SYSDG                DEFAULT
ORDSYS               DEFAULT

40 rows selected.

SQL> select PROFILE,RESOURCE_NAME,LIMIT from dba_profiles where profile like 'DEFAULT';

PROFILE              RESOURCE_NAME        LIMIT
-------------------- -------------------- --------------------
DEFAULT              COMPOSITE_LIMIT      UNLIMITED
DEFAULT              SESSIONS_PER_USER    UNLIMITED
DEFAULT              CPU_PER_SESSION      UNLIMITED
DEFAULT              CPU_PER_CALL         UNLIMITED
DEFAULT              LOGICAL_READS_PER_SE UNLIMITED
                     SSION

DEFAULT              LOGICAL_READS_PER_CA UNLIMITED
                     LL

DEFAULT              IDLE_TIME            UNLIMITED
DEFAULT              CONNECT_TIME         UNLIMITED
DEFAULT              PRIVATE_SGA          UNLIMITED
DEFAULT              FAILED_LOGIN_ATTEMPT 10
                     S

DEFAULT              PASSWORD_LIFE_TIME   180
DEFAULT              PASSWORD_REUSE_TIME  UNLIMITED
DEFAULT              PASSWORD_REUSE_MAX   UNLIMITED
DEFAULT              PASSWORD_VERIFY_FUNC NULL
                     TION

DEFAULT              PASSWORD_LOCK_TIME   1
DEFAULT              PASSWORD_GRACE_TIME  7
DEFAULT              INACTIVE_ACCOUNT_TIM UNLIMITED
                     E


17 rows selected.

SQL> select PROFILE,RESOURCE_NAME,LIMIT,RESOURCE_TYPE FROM dba_profiles;

PROFILE              RESOURCE_NAME        LIMIT                RESOURCE
-------------------- -------------------- -------------------- --------
DEFAULT              COMPOSITE_LIMIT      UNLIMITED            KERNEL
DEFAULT              SESSIONS_PER_USER    UNLIMITED            KERNEL
DEFAULT              CPU_PER_SESSION      UNLIMITED            KERNEL
DEFAULT              CPU_PER_CALL         UNLIMITED            KERNEL
DEFAULT              LOGICAL_READS_PER_SE UNLIMITED            KERNEL
                     SSION

DEFAULT              LOGICAL_READS_PER_CA UNLIMITED            KERNEL
                     LL

DEFAULT              IDLE_TIME            UNLIMITED            KERNEL
DEFAULT              CONNECT_TIME         UNLIMITED            KERNEL
DEFAULT              PRIVATE_SGA          UNLIMITED            KERNEL
DEFAULT              FAILED_LOGIN_ATTEMPT 10                   PASSWORD
                     S

DEFAULT              PASSWORD_LIFE_TIME   180                  PASSWORD
DEFAULT              PASSWORD_REUSE_TIME  UNLIMITED            PASSWORD
DEFAULT              PASSWORD_REUSE_MAX   UNLIMITED            PASSWORD
DEFAULT              PASSWORD_VERIFY_FUNC NULL                 PASSWORD
                     TION

DEFAULT              PASSWORD_LOCK_TIME   1                    PASSWORD
DEFAULT              PASSWORD_GRACE_TIME  7                    PASSWORD
DEFAULT              INACTIVE_ACCOUNT_TIM UNLIMITED            PASSWORD
                     E

ORA_STIG_PROFILE     COMPOSITE_LIMIT      DEFAULT              KERNEL
ORA_STIG_PROFILE     SESSIONS_PER_USER    DEFAULT              KERNEL
ORA_STIG_PROFILE     CPU_PER_SESSION      DEFAULT              KERNEL
ORA_STIG_PROFILE     CPU_PER_CALL         DEFAULT              KERNEL
ORA_STIG_PROFILE     LOGICAL_READS_PER_SE DEFAULT              KERNEL
                     SSION

ORA_STIG_PROFILE     LOGICAL_READS_PER_CA DEFAULT              KERNEL
                     LL

ORA_STIG_PROFILE     IDLE_TIME            15                   KERNEL
ORA_STIG_PROFILE     CONNECT_TIME         DEFAULT              KERNEL
ORA_STIG_PROFILE     PRIVATE_SGA          DEFAULT              KERNEL
ORA_STIG_PROFILE     FAILED_LOGIN_ATTEMPT 3                    PASSWORD
                     S

ORA_STIG_PROFILE     PASSWORD_LIFE_TIME   60                   PASSWORD
ORA_STIG_PROFILE     PASSWORD_REUSE_TIME  365                  PASSWORD
ORA_STIG_PROFILE     PASSWORD_REUSE_MAX   10                   PASSWORD
ORA_STIG_PROFILE     PASSWORD_VERIFY_FUNC ORA12C_STIG_VERIFY_F PASSWORD
                     TION                 UNCTION

ORA_STIG_PROFILE     PASSWORD_LOCK_TIME   UNLIMITED            PASSWORD
ORA_STIG_PROFILE     PASSWORD_GRACE_TIME  5                    PASSWORD
ORA_STIG_PROFILE     INACTIVE_ACCOUNT_TIM 35                   PASSWORD
                     E


34 rows selected.

SQL> create profile prof_profile limit
  2  FAILED_LOGIN_ATTEMPTS 5
  3  IDLE_TIME 20
  4  PASSWORD_LIFE_TIME 150
  5  PASSWORD_LOCK_TIME 3
  6  PASSWORD_GRACE_TIME 8
  7  SESSIONS_PER_USER 2
  8  ;

Profile created.

SQL> select PROFILE,RESOURCE_NAME,LIMIT,RESOURCE_TYPE FROM dba_profiles where profiles like 'PROF_PROFILE';
select PROFILE,RESOURCE_NAME,LIMIT,RESOURCE_TYPE FROM dba_profiles where profiles like 'PROF_PROFILE'
                                                                         *
ERROR at line 1:
ORA-00904: "PROFILES": invalid identifier


SQL> select PROFILE,RESOURCE_NAME,LIMIT,RESOURCE_TYPE FROM dba_profiles where profile like 'PROF_PROFILE';

PROFILE              RESOURCE_NAME        LIMIT                RESOURCE
-------------------- -------------------- -------------------- --------
PROF_PROFILE         COMPOSITE_LIMIT      DEFAULT              KERNEL
PROF_PROFILE         SESSIONS_PER_USER    2                    KERNEL
PROF_PROFILE         CPU_PER_SESSION      DEFAULT              KERNEL
PROF_PROFILE         CPU_PER_CALL         DEFAULT              KERNEL
PROF_PROFILE         LOGICAL_READS_PER_SE DEFAULT              KERNEL
                     SSION

PROF_PROFILE         LOGICAL_READS_PER_CA DEFAULT              KERNEL
                     LL

PROF_PROFILE         IDLE_TIME            20                   KERNEL
PROF_PROFILE         CONNECT_TIME         DEFAULT              KERNEL
PROF_PROFILE         PRIVATE_SGA          DEFAULT              KERNEL
PROF_PROFILE         FAILED_LOGIN_ATTEMPT 5                    PASSWORD
                     S

PROF_PROFILE         PASSWORD_LIFE_TIME   150                  PASSWORD
PROF_PROFILE         PASSWORD_REUSE_TIME  DEFAULT              PASSWORD
PROF_PROFILE         PASSWORD_REUSE_MAX   DEFAULT              PASSWORD
PROF_PROFILE         PASSWORD_VERIFY_FUNC DEFAULT              PASSWORD
                     TION

PROF_PROFILE         PASSWORD_LOCK_TIME   3                    PASSWORD
PROF_PROFILE         PASSWORD_GRACE_TIME  8                    PASSWORD
PROF_PROFILE         INACTIVE_ACCOUNT_TIM DEFAULT              PASSWORD
                     E


17 rows selected.

SQL> alter user bhisma profile prof_profile;

User altered.

SQL> select username,profile from dba_users where username like 'BHISMA';

USERNAME             PROFILE
-------------------- --------------------
BHISMA               PROF_PROFILE

1 row selected.

SQL> CONN BHISMA/ORACLE
ERROR:
ORA-01017: invalid username/password; logon denied


Warning: You are no longer connected to ORACLE.
SQL> conn bhisma/oracle
Connected.
SQL> show user
USER is "BHISMA"
SQL> conn / as sysdba
Connected.
SQL> alter user bhisma profile default_profile;
alter user bhisma profile default_profile
*
ERROR at line 1:
ORA-02380: profile DEFAULT_PROFILE does not exist


SQL> alter user bhisma profile default;

User altered.

SQL> ALTER PROFILE PROF_PROFILE LIMIT FAILED_LOGIN_ATTEMPTS 10;

Profile altered.

SQL> ALTER PROFILE PROF_PROFILE LIMIT PASSWORD_LIFE_TIME 200
  2  ;

Profile altered.

SQL> ALTER PROFILE PROF_PROFILE LIMIT IDLE_TIME 25;

Profile altered.

SQL>  ALTER PROFILE DEFAULT LIMIT FAILED_LOGIN_ATTEMPTS 12;

Profile altered.

SQL> desc dba_profiles
 Name                                                                                                              Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 PROFILE                                                                                                           NOT NULL VARCHAR2(128)
 RESOURCE_NAME                                                                                                     NOT NULL VARCHAR2(32)
 RESOURCE_TYPE                                                                                                              VARCHAR2(8)
 LIMIT                                                                                                                      VARCHAR2(128)
 COMMON                                                                                                                     VARCHAR2(3)
 INHERITED                                                                                                                  VARCHAR2(3)
 IMPLICIT                                                                                                                   VARCHAR2(3)

SQL> select PROFILE,RESOURCE_NAME,RESOURCE_TYPE,LIMIT,COMMON,INHERITED,IMPLICIT from dba_profiles;

PROFILE              RESOURCE_NAME        RESOURCE LIMIT                COM INH IMP
-------------------- -------------------- -------- -------------------- --- --- ---
DEFAULT              COMPOSITE_LIMIT      KERNEL   UNLIMITED            NO  NO  NO
DEFAULT              SESSIONS_PER_USER    KERNEL   UNLIMITED            NO  NO  NO
DEFAULT              CPU_PER_SESSION      KERNEL   UNLIMITED            NO  NO  NO
DEFAULT              CPU_PER_CALL         KERNEL   UNLIMITED            NO  NO  NO
DEFAULT              LOGICAL_READS_PER_SE KERNEL   UNLIMITED            NO  NO  NO
                     SSION

DEFAULT              LOGICAL_READS_PER_CA KERNEL   UNLIMITED            NO  NO  NO
                     LL

DEFAULT              IDLE_TIME            KERNEL   UNLIMITED            NO  NO  NO
DEFAULT              CONNECT_TIME         KERNEL   UNLIMITED            NO  NO  NO
DEFAULT              PRIVATE_SGA          KERNEL   UNLIMITED            NO  NO  NO
DEFAULT              FAILED_LOGIN_ATTEMPT PASSWORD 12                   NO  NO  NO
                     S

DEFAULT              PASSWORD_LIFE_TIME   PASSWORD 180                  NO  NO  NO
DEFAULT              PASSWORD_REUSE_TIME  PASSWORD UNLIMITED            NO  NO  NO
DEFAULT              PASSWORD_REUSE_MAX   PASSWORD UNLIMITED            NO  NO  NO
DEFAULT              PASSWORD_VERIFY_FUNC PASSWORD NULL                 NO  NO  NO
                     TION

DEFAULT              PASSWORD_LOCK_TIME   PASSWORD 1                    NO  NO  NO
DEFAULT              PASSWORD_GRACE_TIME  PASSWORD 7                    NO  NO  NO
DEFAULT              INACTIVE_ACCOUNT_TIM PASSWORD UNLIMITED            NO  NO  NO
                     E

ORA_STIG_PROFILE     COMPOSITE_LIMIT      KERNEL   DEFAULT              NO  NO  NO
ORA_STIG_PROFILE     SESSIONS_PER_USER    KERNEL   DEFAULT              NO  NO  NO
ORA_STIG_PROFILE     CPU_PER_SESSION      KERNEL   DEFAULT              NO  NO  NO
ORA_STIG_PROFILE     CPU_PER_CALL         KERNEL   DEFAULT              NO  NO  NO
ORA_STIG_PROFILE     LOGICAL_READS_PER_SE KERNEL   DEFAULT              NO  NO  NO
                     SSION

ORA_STIG_PROFILE     LOGICAL_READS_PER_CA KERNEL   DEFAULT              NO  NO  NO
                     LL

ORA_STIG_PROFILE     IDLE_TIME            KERNEL   15                   NO  NO  NO
ORA_STIG_PROFILE     CONNECT_TIME         KERNEL   DEFAULT              NO  NO  NO
ORA_STIG_PROFILE     PRIVATE_SGA          KERNEL   DEFAULT              NO  NO  NO
ORA_STIG_PROFILE     FAILED_LOGIN_ATTEMPT PASSWORD 3                    NO  NO  NO
                     S

ORA_STIG_PROFILE     PASSWORD_LIFE_TIME   PASSWORD 60                   NO  NO  NO
ORA_STIG_PROFILE     PASSWORD_REUSE_TIME  PASSWORD 365                  NO  NO  NO
ORA_STIG_PROFILE     PASSWORD_REUSE_MAX   PASSWORD 10                   NO  NO  NO
ORA_STIG_PROFILE     PASSWORD_VERIFY_FUNC PASSWORD ORA12C_STIG_VERIFY_F NO  NO  NO
                     TION                          UNCTION

ORA_STIG_PROFILE     PASSWORD_LOCK_TIME   PASSWORD UNLIMITED            NO  NO  NO
ORA_STIG_PROFILE     PASSWORD_GRACE_TIME  PASSWORD 5                    NO  NO  NO
ORA_STIG_PROFILE     INACTIVE_ACCOUNT_TIM PASSWORD 35                   NO  NO  NO
                     E

PROF_PROFILE         COMPOSITE_LIMIT      KERNEL   DEFAULT              NO  NO  NO
PROF_PROFILE         SESSIONS_PER_USER    KERNEL   2                    NO  NO  NO
PROF_PROFILE         CPU_PER_SESSION      KERNEL   DEFAULT              NO  NO  NO
PROF_PROFILE         CPU_PER_CALL         KERNEL   DEFAULT              NO  NO  NO
PROF_PROFILE         LOGICAL_READS_PER_SE KERNEL   DEFAULT              NO  NO  NO
                     SSION

PROF_PROFILE         LOGICAL_READS_PER_CA KERNEL   DEFAULT              NO  NO  NO
                     LL

PROF_PROFILE         IDLE_TIME            KERNEL   25                   NO  NO  NO
PROF_PROFILE         CONNECT_TIME         KERNEL   DEFAULT              NO  NO  NO
PROF_PROFILE         PRIVATE_SGA          KERNEL   DEFAULT              NO  NO  NO
PROF_PROFILE         FAILED_LOGIN_ATTEMPT PASSWORD 10                   NO  NO  NO
                     S

PROF_PROFILE         PASSWORD_LIFE_TIME   PASSWORD 200                  NO  NO  NO
PROF_PROFILE         PASSWORD_REUSE_TIME  PASSWORD DEFAULT              NO  NO  NO
PROF_PROFILE         PASSWORD_REUSE_MAX   PASSWORD DEFAULT              NO  NO  NO
PROF_PROFILE         PASSWORD_VERIFY_FUNC PASSWORD DEFAULT              NO  NO  NO
                     TION

PROF_PROFILE         PASSWORD_LOCK_TIME   PASSWORD 3                    NO  NO  NO
PROF_PROFILE         PASSWORD_GRACE_TIME  PASSWORD 8                    NO  NO  NO
PROF_PROFILE         INACTIVE_ACCOUNT_TIM PASSWORD DEFAULT              NO  NO  NO
                     E


51 rows selected.

SQL> select * from dba_profiles;

PROFILE              RESOURCE_NAME        RESOURCE LIMIT                COM INH IMP
-------------------- -------------------- -------- -------------------- --- --- ---
DEFAULT              COMPOSITE_LIMIT      KERNEL   UNLIMITED            NO  NO  NO
DEFAULT              SESSIONS_PER_USER    KERNEL   UNLIMITED            NO  NO  NO
DEFAULT              CPU_PER_SESSION      KERNEL   UNLIMITED            NO  NO  NO
DEFAULT              CPU_PER_CALL         KERNEL   UNLIMITED            NO  NO  NO
DEFAULT              LOGICAL_READS_PER_SE KERNEL   UNLIMITED            NO  NO  NO
                     SSION

DEFAULT              LOGICAL_READS_PER_CA KERNEL   UNLIMITED            NO  NO  NO
                     LL

DEFAULT              IDLE_TIME            KERNEL   UNLIMITED            NO  NO  NO
DEFAULT              CONNECT_TIME         KERNEL   UNLIMITED            NO  NO  NO
DEFAULT              PRIVATE_SGA          KERNEL   UNLIMITED            NO  NO  NO
DEFAULT              FAILED_LOGIN_ATTEMPT PASSWORD 12                   NO  NO  NO
                     S

DEFAULT              PASSWORD_LIFE_TIME   PASSWORD 180                  NO  NO  NO
DEFAULT              PASSWORD_REUSE_TIME  PASSWORD UNLIMITED            NO  NO  NO
DEFAULT              PASSWORD_REUSE_MAX   PASSWORD UNLIMITED            NO  NO  NO
DEFAULT              PASSWORD_VERIFY_FUNC PASSWORD NULL                 NO  NO  NO
                     TION

DEFAULT              PASSWORD_LOCK_TIME   PASSWORD 1                    NO  NO  NO
DEFAULT              PASSWORD_GRACE_TIME  PASSWORD 7                    NO  NO  NO
DEFAULT              INACTIVE_ACCOUNT_TIM PASSWORD UNLIMITED            NO  NO  NO
                     E

ORA_STIG_PROFILE     COMPOSITE_LIMIT      KERNEL   DEFAULT              NO  NO  NO
ORA_STIG_PROFILE     SESSIONS_PER_USER    KERNEL   DEFAULT              NO  NO  NO
ORA_STIG_PROFILE     CPU_PER_SESSION      KERNEL   DEFAULT              NO  NO  NO
ORA_STIG_PROFILE     CPU_PER_CALL         KERNEL   DEFAULT              NO  NO  NO
ORA_STIG_PROFILE     LOGICAL_READS_PER_SE KERNEL   DEFAULT              NO  NO  NO
                     SSION

ORA_STIG_PROFILE     LOGICAL_READS_PER_CA KERNEL   DEFAULT              NO  NO  NO
                     LL

ORA_STIG_PROFILE     IDLE_TIME            KERNEL   15                   NO  NO  NO
ORA_STIG_PROFILE     CONNECT_TIME         KERNEL   DEFAULT              NO  NO  NO
ORA_STIG_PROFILE     PRIVATE_SGA          KERNEL   DEFAULT              NO  NO  NO
ORA_STIG_PROFILE     FAILED_LOGIN_ATTEMPT PASSWORD 3                    NO  NO  NO
                     S

ORA_STIG_PROFILE     PASSWORD_LIFE_TIME   PASSWORD 60                   NO  NO  NO
ORA_STIG_PROFILE     PASSWORD_REUSE_TIME  PASSWORD 365                  NO  NO  NO
ORA_STIG_PROFILE     PASSWORD_REUSE_MAX   PASSWORD 10                   NO  NO  NO
ORA_STIG_PROFILE     PASSWORD_VERIFY_FUNC PASSWORD ORA12C_STIG_VERIFY_F NO  NO  NO
                     TION                          UNCTION

ORA_STIG_PROFILE     PASSWORD_LOCK_TIME   PASSWORD UNLIMITED            NO  NO  NO
ORA_STIG_PROFILE     PASSWORD_GRACE_TIME  PASSWORD 5                    NO  NO  NO
ORA_STIG_PROFILE     INACTIVE_ACCOUNT_TIM PASSWORD 35                   NO  NO  NO
                     E

PROF_PROFILE         COMPOSITE_LIMIT      KERNEL   DEFAULT              NO  NO  NO
PROF_PROFILE         SESSIONS_PER_USER    KERNEL   2                    NO  NO  NO
PROF_PROFILE         CPU_PER_SESSION      KERNEL   DEFAULT              NO  NO  NO
PROF_PROFILE         CPU_PER_CALL         KERNEL   DEFAULT              NO  NO  NO
PROF_PROFILE         LOGICAL_READS_PER_SE KERNEL   DEFAULT              NO  NO  NO
                     SSION

PROF_PROFILE         LOGICAL_READS_PER_CA KERNEL   DEFAULT              NO  NO  NO
                     LL

PROF_PROFILE         IDLE_TIME            KERNEL   25                   NO  NO  NO
PROF_PROFILE         CONNECT_TIME         KERNEL   DEFAULT              NO  NO  NO
PROF_PROFILE         PRIVATE_SGA          KERNEL   DEFAULT              NO  NO  NO
PROF_PROFILE         FAILED_LOGIN_ATTEMPT PASSWORD 10                   NO  NO  NO
                     S

PROF_PROFILE         PASSWORD_LIFE_TIME   PASSWORD 200                  NO  NO  NO
PROF_PROFILE         PASSWORD_REUSE_TIME  PASSWORD DEFAULT              NO  NO  NO
PROF_PROFILE         PASSWORD_REUSE_MAX   PASSWORD DEFAULT              NO  NO  NO
PROF_PROFILE         PASSWORD_VERIFY_FUNC PASSWORD DEFAULT              NO  NO  NO
                     TION

PROF_PROFILE         PASSWORD_LOCK_TIME   PASSWORD 3                    NO  NO  NO
PROF_PROFILE         PASSWORD_GRACE_TIME  PASSWORD 8                    NO  NO  NO
PROF_PROFILE         INACTIVE_ACCOUNT_TIM PASSWORD DEFAULT              NO  NO  NO
                     E


51 rows selected.

SQL> create user deborshirbap identified by oracle default tablespace udoy quota unlimited on udoy profile prof_profile;

User created.

SQL> select username,profile from dba_users where username like 'DEBORSHIRBAP';

USERNAME             PROFILE
-------------------- --------------------
DEBORSHIRBAP         PROF_PROFILE

1 row selected.

SQL>


_**TERMINAL 2:**_

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.77                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Wed Nov 19 22:20:37 2025 from anirbanbasak.lan
[oracle@localhost ~]$ ls -ltr
total 12
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Videos
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Templates
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Public
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Pictures
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Music
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Downloads
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Documents
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Desktop
-rw-r--r--. 1 oracle oinstall  976 Nov 19 22:56 grant.sql
-rw-r--r--. 1 oracle oinstall 3219 Nov 19 22:56 anirban.sql
-rw-r--r--. 1 oracle oinstall 1946 Nov 19 23:52 test.sql
[oracle@localhost ~]$ vi anirban.sql
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Nov 20 00:26:43 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> desc dba_tab_privs
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 GRANTEE                                            VARCHAR2(128)
 OWNER                                              VARCHAR2(128)
 TABLE_NAME                                         VARCHAR2(128)
 GRANTOR                                            VARCHAR2(128)
 PRIVILEGE                                          VARCHAR2(40)
 GRANTABLE                                          VARCHAR2(3)
 HIERARCHY                                          VARCHAR2(3)
 COMMON                                             VARCHAR2(3)
 TYPE                                               VARCHAR2(24)
 INHERITED                                          VARCHAR2(3)

SQL> !pwd
/home/oracle

SQL> ls -ltr
SP2-0042: unknown command "ls -ltr" - rest of line ignored.
SQL> !
[oracle@localhost ~]$ ls -ltr
total 20
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Videos
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Templates
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Public
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Pictures
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Music
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Downloads
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Documents
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Desktop
-rw-r--r--. 1 oracle oinstall  976 Nov 19 22:56 grant.sql
-rw-r--r--. 1 oracle oinstall 3219 Nov 20 00:19 anirban.sql
-rw-r--r--. 1 oracle oinstall 2007 Nov 20 00:43 test.sql
-rw-r--r--. 1 oracle oinstall 3420 Nov 20 00:44 bhisma.sql
-rw-r--r--. 1 oracle oinstall 1520 Nov 20 00:51 grants.sql
[oracle@localhost ~]$ rm bhism.sql
rm: cannot remove ‘bhism.sql’: No such file or directory
[oracle@localhost ~]$ rm bhisma.sql
[oracle@localhost ~]$ ls -ltr
total 16
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Videos
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Templates
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Public
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Pictures
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Music
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Downloads
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Documents
drwxr-xr-x. 2 oracle oinstall    6 Sep 22 12:55 Desktop
-rw-r--r--. 1 oracle oinstall  976 Nov 19 22:56 grant.sql
-rw-r--r--. 1 oracle oinstall 3219 Nov 20 00:19 anirban.sql
-rw-r--r--. 1 oracle oinstall 2007 Nov 20 00:43 test.sql
-rw-r--r--. 1 oracle oinstall 1520 Nov 20 00:51 grants.sql
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [prod] ? prod
The Oracle base remains unchanged with value /u01/app/oracle
[oracle@localhost ~]$ sqlplus bhisma/oracle

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Nov 20 01:36:15 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Last Successful login time: Thu Nov 20 2025 01:34:57 +05:30

Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0



