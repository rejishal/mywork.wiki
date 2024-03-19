https://support.dbagenesis.com/post/rman-duplicate-from-active-database#viewer-892gs

https://oracledbwr.com/duplicate-a-database-using-rman-in-oracle-database-19c-release/

https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/rman-duplicating-databases.html#GUID-0AA76E9C-72CD-41CD-989E-BFA97857FC06 



`SID_LIST_LISTENER =
  (SID_LIST =
    (SID_DESC =
      (ORACLE_HOME = /u01/app/oracle/product/19.3/dbhome_1)
      (SID_NAME = ECMAINT)
    )
  )
  
  
clone =
 (DESCRIPTION = 
   (ADDRESS_LIST =
     (ADDRESS = (PROTOCOL = TCP)(HOST = vlmazecinstdb.fisdev.local)(PORT = 1521))
   )
 (CONNECT_DATA =
   (SERVICE_NAME = ECMAINT)
 )
)


scp $ORACLE_HOME/dbs/initECMAINT.ora $ORACLE_HOME/dbs/orapwECMAINT e5579792@vlmazecinstdb.fisdev.local:/tmp

chmod 777 /tmp/initECMAINT.ora /tmp/orapwECMAINT
cp /tmp/initECMAINT.ora /tmp/orapwECMAINT /u01/app/oracle/product/19.3/dbhome_1/dbs

mkdir -p /u01/app/oracle/admin/ECMAINT/adump
mkdir -p /u01/app/oracle/oradata/ECMAINT
mkdir -p /u01/app/oracle/recovery_area/ECMAINT



/u01/app/oracle/oradata/ECMAINT
mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1/dbs

*.db_file_name_convert='/u01/app/oracle/product/19.0.0/dbhome_1/dbs','/u01/app/oracle/oradata/ECMAINT'



export ORACLE_SID=ECMAINT

sqlplus / as sysdba
SQL> startup nomount;
SQL> exit;


rman target sys auxiliary sys@clone

duplicate target database to ECMAINT from active database nofilenamecheck;

startup pfile='/u01/app/oracle/product/19.3/dbhome_1/dbs/initECMAINT.ora'

startup spfile='/u01/app/oracle/product/19.3/dbhome_1/dbs/spfileECMAINT.ora'`