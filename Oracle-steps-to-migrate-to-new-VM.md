Steps to Migrate DB to new VM
--------------------------------
/usr/sbin/groupadd -g 54321 oinstall

/usr/sbin/groupadd -g 54327 asmdba
/usr/sbin/groupadd -g 54328 asmoper
/usr/sbin/groupadd -g 54322 dba
groupadd -g 54323 oper
/usr/sbin/groupadd -g 54324 backupdba
/usr/sbin/groupadd -g 54325 dgdba
/usr/sbin/groupadd -g 54326 kmdba
/usr/sbin/groupadd -g 54330 racdba

/usr/sbin/useradd -u 54321 -g oinstall -G dba,asmdba,backupdba,dgdba,kmdba,racdba oracle
/usr/sbin/useradd -u 54331 -g oinstall -G dba,asmdba,backupdba,dgdba,kmdba,racdba grid


/usr/sbin/usermod -g oinstall -G dba,asmdba,backupdba,dgdba,kmdba,racdba,oper oracle

[e5579792@vlmazecinstdb limits.d]$ more 99-oracle-limits.conf
oracle              soft    nproc    2047
oracle              hard    nproc    16384
oracle              soft    nofile   1024
oracle              hard    nofile   65536
oracle              soft    stack    10240
oracle              hard    stack    10240
oracle              soft    memlock  32403456
oracle              hard    memlock  32403456

yum install -y bc
yum install -y binutils
yum install -y compat-openssl11
yum install -y elfutils-libelf
yum install -y fontconfig
yum install -y glibc
yum install -y glibc-devel
yum install -y ksh
yum install -y libaio
yum install -y libasan
yum install -y liblsan
yum install -y libX11
yum install -y libXau
yum install -y libXi
yum install -y libXrender
yum install -y libXtst
yum install -y libxcrypt-compat
yum install -y libgcc
yum install -y libibverbs
yum install -y libnsl
yum install -y librdmacm
yum install -y libstdc++
yum install -y libxcb
yum install -y libvirt-libs
yum install -y make
yum install -y policycoreutils
yum install -y policycoreutils-python-utils
yum install -y smartmontools
yum install -y sysstat

yum install -y glibc-headers (for application development only)
yum install -y ipmiutil (for Intelligent Platform Management Interface)
yum install -y libnsl2 (for Oracle Database Client only)
yum install -y libnsl2-devel (for Oracle Database Client only)
yum install -y net-tools (for Oracle RAC and Oracle Clusterware)
yum install -y nfs-utils (for Oracle ACFS)



scp e5579792@vlmazecinstdb.fisdev.local:/u01/soft/database/installer/V982063-01.zip .

scp e5579792@vlmazecperfdb03.fisdev.local:/u01/soft/database/patches/p36092868_1922000DBRU_Generic.zip .

wget --http-user=rejishal.tharamakkandi@fisglobal.com --http-password=******  --no-check-certificate --output-document=p36233263_190000_Linux-x86-64.zip "https://updates.oracle.com/Orion/Services/download/p36233263_190000_Linux-x86-64.zip?aru=25638263&patch_file=p36233263_190000_Linux-x86-64.zip"



$ORACLE_HOME/runInstaller -createGoldImage -destinationLocation /u01/soft/database/images -silent

scp e5579792@vlmazecinstdb.fisdev.local:/u01/soft/database/images/db_home_2024-05-24_05-30-45AM.zip .


mkdir -p /u01/app/oracle
mkdir -p /u01/app/oraInventory
chown -R oracle:oinstall /u01/app/oracle
chown -R oracle:oinstall /u01/app/oraInventory
chmod -R 775 /u01/app

mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1
mkdir -p /u01/app/oracle/product/19c/dbhome_1
cd /u01/app/oracle/product/19.0.0/dbhome_1
unzip -q db_home_2024-05-24_05-30-45AM.zip


scp e5579792@vlmazecinstdb.fisdev.local:/tmp/db_* .
scp e5579792@vlmazecstdb.fisdev.local:/tmp/db_* .


scp db_install.rsp e5579792@vlmazecstdb.fisdev.local:/tmp
/u01/app/oracle/product/19.0.0/dbhome_1/runInstaller -ignoreInternalDriverError -silent -responseFile /tmp/db_install.rsp

mkdir -p /u01/tmp


export CV_ASSUME_DISTID=RHEL8
export TMP=/u01/tmp
export TEMP=/u01/tmp


/u01/app/oracle/product/19c/dbhome_1/runInstaller -ignorePrereq -ignoreInternalDriverError -silent -responseFile /u01/soft/db_2024-05-24_06-37-07AM.rsp



 
 
https://support.dbagenesis.com/post/rman-duplicate-from-active-database

LISTENER =
  (DESCRIPTION_LIST =
    (DESCRIPTION =
      (ADDRESS = (PROTOCOL = TCP)(HOST = vlmazecstdb.fisdev.local)(PORT = 1521))
    )
  )

SID_LIST_LISTENER =
  (SID_LIST =
    (SID_DESC =
      (ORACLE_HOME = /u01/app/oracle/product/19.0.0/dbhome_1)
      (SID_NAME = ECDB)
    )
  )

lsnrctl start listener

clone =
 (DESCRIPTION = 
   (ADDRESS_LIST =
     (ADDRESS = (PROTOCOL = TCP)(HOST = vlmazecstdb.fisdev.local)(PORT = 1521))
   )
 (CONNECT_DATA =
   (SERVICE_NAME = ECDB)
 )
)


scp $ORACLE_HOME/dbs/initECDB.ora $ORACLE_HOME/dbs/orapwECDB e5579792@vlmazecstdb.fisdev.local:/tmp



chmod 777 initECDB.ora orapwECDB



cp /tmp/initECDB.ora /tmp/orapwECDB /u01/app/oracle/product/19.0.0/dbhome_1/dbs

mkdir -p /u01/app/oracle/oradata/ECDB
mkdir -p /u01/app/oracle/admin/ECDB/adump
mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1/javavm/admin/
mkdir -p /u01/app/oracle/cfgtoollogs/dbua/upgrade2022-03-06_01-38-16AM/ECDB
mkdir -p /u01/app/oracle/admin/ECDB/ECDATA_DIR
mkdir -p /u01/backup/daily_backup
mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/xml
mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/xml/schema
mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1/md/admin
mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1/OPatch
mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1/ccr/state
mkdir -p /u01/app/oracle/admin/ECDB/dpdump/
mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1/ccr/state
mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1/QOpatch
mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/log
mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1


export ORACLE_SID=ECDB

sqlplus / as sysdba
SQL> startup nomount;
SQL> exit;


rman target sys auxiliary sys@clone

duplicate target database to ECDB from active database nofilenamecheck;
