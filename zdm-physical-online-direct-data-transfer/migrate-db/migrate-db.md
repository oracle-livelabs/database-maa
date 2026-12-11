# Migrate database

## Introduction

Estimated Time: 45 minutes

### Objectives

In this lab

* You will prepare a response file for database migration.

* You will perform a database migration evalution.

* You will perform the actual database migration.

### Prerequisites

* All previous labs have been successfully completed.

## Task 1 : Prepare response file

1. Login to ZDM service host.

    Login to ZDM service host using private IP and ssh key.

2. Switch user to **zdmuser**.

    Switch user to **zdmuser** using below command.

    **sudo su - zdmuser**
      
3. Prepare a response file.

    Below is a sample response file which you can use for ZDM Physical Online Migration with Direct Data Transfer.
   
    ```text 
    <copy>
    TGT_DB_UNIQUE_NAME=ORCL_T
    MIGRATION_METHOD=ONLINE_PHYSICAL
    DATA_TRANSFER_MEDIUM=DIRECT
    ZDM_RMAN_DIRECT_METHOD=RESTORE_FROM_SERVICE
    ZDM_SRC_DB_RESTORE_SERVICE_NAME=ORCL
    PLATFORM_TYPE=VMDB
    SHUTDOWN_SRC=TRUE

    </copy>
    ```

    Below is a brief description of the parameters used in the above response file.

    TGT\_DB\_UNIQUE\_NAME - Value of target database DB\_UNIQUE\_NAME (ORCL\_T is the one for this lab).

    MIGRATION\_METHOD - Specifies the migration method used (ONLINE\_PHYSICAL is used in this lab).

    DATA\_TRANSFER\_MEDIUM - Specifies the media used for source database backup (DIRECT Data Trasfer is used in this lab).

    ZDM\_RMAN\_DIRECT\_METHOD - specifies the RMAN method (restore from service or active duplicate) to use when 
    DATA\_TRANSFER\_MEDIUM=DIRECT data transfer method is specified. We are using RESTORE\_FROM\_SERVICE in this lab.

    ZDM\_SRC\_DB\_RESTORE\_SERVICE\_NAME - specifies the fully qualified name of the service on the source database to be used by RMAN.

    PLATFORM_TYPE - Specifies the target database platform (VMDB is used for this lab which indicates target platform is Oracle Cloud Infrastructure(OCI) virtual machine or bare metal).

    SHUTDOWN_SRC - Specifies whether or not to shut down the source database after migration completes (TRUE indicates source database will be shutdown after migration).

    Please refer below document for more details about each parameter.

    https://docs.oracle.com/en/database/oracle/zero-downtime-migration/index.html

    Save the response file parameters to a file named as **physical\_online.rsp** under directory **/home/zdmuser**.

    Please note that this lab is using minimal parameters for migration , however more flexibility and control can be achieved by using other available options in the below document.

    https://docs.oracle.com/en/database/oracle/zero-downtime-migration/index.html

   
## Task 2 : Perform database migration evaluation.

Database migration evaluation allows you to check whether the pre-requisites for the migration is in place. This will not initiate any migration , it will simply perform the checks.

1. Login to ZDM service host.

    Login to ZDM service host using private IP and private key file.

    Switch user to **zdmuser** using below command.

    **sudo su - zdmuser**

2. Check the status of ZDM service.

    Execute below commands.

    **export ZDM_HOME=/home/zdmuser/zdmhome**

    **$ZDM_HOME/bin/zdmservice status**

    Ensure that **Running** shows as **true** as below.

    ![Image showing zdm servive status output](./images/lab7-t1-s2.png)

    If **Running** shows as **false** which means ZDM service is in stopped status and you need to start it. 
   
    Please use the below command to start the ZDM service.

    **$ZDM_HOME/bin/zdmservice start**

3. Prepare command for ZDM Physical Online Migration Evaluation.

    Use the below sample command for ZDM database migration evaluation and update it as per your environment.

    ```text
    <copy>
    $ZDM_HOME/bin/zdmcli migrate database \
    -sourcesid ORCL \
    -sourcenode zdm-source-db \
    -srcauth zdmauth -srcarg1 user:opc -srcarg2 identity_file:/home/zdmuser/mykey.key -srcarg3 sudo_location:/bin/sudo \
    -targetnode zdm-target-db \
    -rsp /home/zdmuser/physical_online.rsp \
    -tgtauth zdmauth -tgtarg1 user:opc -tgtarg2 identity_file:/home/zdmuser/mykey.key -tgtarg3 sudo_location:/usr/bin/sudo \
    -ignoremissingpatches <JDK bundle patch number of source> \
    -eval
    </copy>
    ```
  
    Below is a brief description of the parameters used in above command.

    -sourcesid  - ORACLE_SID of the source single instance database without Grid Infrastructure.

    -srcauth    - Specify the plug-in-name to access the source database server.

    This lab is using **zdmauth** which requires below arguments.

      * -srcarg1 user: User with sudo privileges used for login to source database.

      * -srcarg2 identity\_file: location of private ssh key(in zdm host) of user specified in srcarg1

      * -srcarg3 sudo\_location: location of sudo command
                 
    -targetnode - Host name of the target database server.

    -rsp        - Location of the ZDM response file.

    -tgtauth    - Specify the plug-in-name to access target database server.

    This lab is using **zdmauth** which requires below arguments.

      * -tgtarg1 user: User with sudo privileges used for login to target database

      * -tgtarg2 identity_file: location of private ssh key(in zdm host) of user specified in tgtarg1

      * -tgtarg3 sudo_location: location of sudo 
      
    -ignoremissingpatches - This parameter is used to specify the patches that are not available in target home compared to source database. You may not need this parameter in case your source and target database are in same version and you have included all one-off patches in source during the database software used for target db creation.
    
    We are using this parameter in this lab since target database is on a different RU compared to source and the JDK bundle patch number of target is different compared to source. Please refer the source database JDK bunlde patch collected in Lab 3. Please note that it is fine to use this parameter since target home has latest JDK bundle patch for the corresponding database RU.

    -eval       - Evaluates the migration job without actually running the migration job against the source and target.

     Please refer below document to know more about the parameters used in migration command.

     https://docs.oracle.com/en/database/oracle/zero-downtime-migration/index.html

4. Perform database migration evaluation.

    Please proceed with the migration evaluation once you have the command given in step 3 updated for your environment.

    ![Image showing execution of migration evaluation command](./images/lab7-t2-s4.png)

    Please provide the SYS password of source database when asked.

    Also note down the migration job ID which is **6** in this case.

5. Monitor the database migration evaluation.

    Check the status of database migration evaluation using below command.

    **$ZDM_HOME/bin/zdmcli query job -jobid 6**

    Here 5 is the jobid.

    You will receive a similar ouput as below.

    ![Image showing intermediate status of migration evaluation](./images/lab7-t2-s5-a.png)

    Continue to execute the status command until all phases have been completed with status **PRECHECK_PASSED** as shown below.

    ![Image showing final status of migration evaluation](./images/lab7-t2-s5-b.png)

## Task 3 : Start database migration

1. Create **HR01.EMP** table in source database.

    You will create a user called **HR01** and a table called **EMP** under PDB called **ORCLPDB** in the source database.

    This is to enable you to perform a quick check on the success of database migration.

    a. Login to source database server.

    Login to source database using Public IP and ssh key.

    b. Login to source container database.

    Switch OS user to **oracle** using below command.

    **sudo su - oracle**

    Set the environment to connect to your database.

    Type **. oraenv** and press **Enter**. 
    
    Enter **ORCL** when asked for **ORACLE\_SID** and then press **Enter** (Enter your ORACLE\_SID if that is different from ORCL).    
   
    Login to container database (CDB) using sqlplus as shown below.
   
    ![Image showing connection to CDB using sqlplus](./images/lab7-t3-s1-b.png)   
    
    c. Switch to pluggable database ORCLPDB.
   
    Execute below commands to check the available PDBs and switch the session from container database to pluggable database.

    **show pdbs**

    **alter session set container=ORCLPDB;**

    You will see similar output as shown below.

    ![Image showing switching the connection to pdb](./images/lab7-t3-s1-c.png)

    d. Create user and table.
    
    Execute below statements while you are connected to ORCLPDB.

     ```text
     <copy>
     create user hr01 identified by "password";
     grant resource , connect to hr01;
     alter user hr01 quota unlimited on users;
     create table hr01.emp(ename varchar2(20),eno number);
     insert into hr01.emp values('Alpha',1);
     insert into hr01.emp values('Beta',2);
     commit;
     </copy>
     ```
   
    You will receive below output.

    ![Image showing HR01 table creation ouput](./images/lab7-t3-s1-d.png)

    e. Verify the data in HR01.EMP table.

    Execute below statement when you are in ORCLPDB.
   
     ```text
     <copy>
     select * from hr01.emp;
     </copy>
     ```

    You will receive the below output which shows that there are 2 rows in HR01.EMP table.

    ![Image showing output of select statement from source database](./images/lab7-t3-s1-e.png)

2. Start the database migration

    You are now good to start the database migration.

    a. Login to ZDM service host.

    Login to ZDM service host using private IP and ssh key.

    b. Switch user to zdmuser.

    Switch user to **zdmuser** using below command.

    **sudo su - zdmuser**
   
    c. Initiate database migration.

    Execute below command to start the database migration and pause it after ZDM\_CONFIGURE\_DG\_SRC phase.

    Typical workflow for ZDM physical online migration is to initiate the miration and pause it after ZDM\_CONFIGURE\_DG\_SRC phase. This allows you to build a Data Guard between source and target database while keeping the source database available for business.

     ```text
     <copy>
     $ZDM_HOME/bin/zdmcli migrate database \
     -sourcesid ORCL \
     -sourcenode zdm-source-db \
     -srcauth zdmauth -srcarg1 user:opc -srcarg2 identity_file:/home/zdmuser/mykey.key -srcarg3 sudo_location:/bin/sudo \
     -targetnode zdm-target-db \
     -rsp /home/zdmuser/physical_online.rsp \
     -tgtauth zdmauth -tgtarg1 user:opc -tgtarg2 identity_file:/home/zdmuser/mykey.key -tgtarg3 sudo_location:/usr/bin/sudo \
    -ignoremissingpatches <JDK bundle patch number of source> \
    -pauseafter ZDM_CONFIGURE_DG_SRC
     </copy>
     ```
    Please provide the SYS password of source database when asked.

    You will receive an output similar to below one.

    ![Image showing the command to start database migration](./images/lab7-t3-s2-c.png)

    Please note down the migration job ID which is 10 in this case.
   
    d. Monitor the database migration using below command.

    **$ZDM_HOME/bin/zdmcli query job -jobid 10**

    You will get an output similar to below.

    ![Image showing interim migration status](./images/lab7-t3-s2-d.png)

    You will see the **JOB\_TYPE** is **MIGRATE** which is different from **JOB\_TYPE** (EVAL) for the database migration evaluation.
      
    Continue to monitor the status until all phases until **ZDM\_DG\_CONFIGURE\_SRC** have been completed with **COMPLETED** status as shown below.

    ![Image showing final status of migration](./images/lab7-t3-s2-d-2.png)

    ZDM job will be paused at this stage as expected.

    You can contiue with next steps when you have decided to complete the migration which includes database switchover.

3. Complete the database migration.

    You need to resume the ZDM job paused earlier to complete the databse migration.

    Resume the job using below command.

    ```text
       <copy>
       $ZDM_HOME/bin/zdmcli resume job -jobid 10
       </copy>
     ```

    Continue to monitor the job using below command until all the phases have been completed.

    **$ZDM_HOME/bin/zdmcli query job -jobid 10**

    Below is final status after all phases have been completed.

    ![Image showing final status of migration](./images/lab7-t3-s3.png)

4. Verify the database migration.

    ZDM has completed the database migration as seen in the previous output.

    Let's verify the **HR01.EMP** table in target database.

    a. Connect to target database server.

    Connect to target database server using Public IP and ssh key.

    b. Login to target container database.

    Switch user to **oracle** using below command.

    **sudo su - oracle**

    Set the environment to connect to your database.

    Type **. oraenv** and press **Enter**. 
    
    Enter **ORCL** when asked for **ORACLE\_SID** and then press **Enter** (Enter your ORACLE\_SID if that is different).

    Login to container database(CDB) using sqlplus as shown below.
   
    ![Image showing connection to CDB using sqlplus](./images/lab7-t3-s4-b.png)

   c. Verify the database role.

    Execute below statements.
      
    **show parameter db\_unique**
      
    **select name,database\_role from v$database;**

    Below is sample output.
     
    ![Image showing connection to CDB using sqlplus](./images/lab7-t3-s4-c.png)

   
    d. Switch to pluggable database ORCLPDB.

    Switch to pluggable database ORCLPDB using below command. 
   
    **alter session set container=ORCLPDB;**

    e. Check for number of rows in HR01.EMP table.

    Execute below SQL query.

     ```text
     <copy>
     select * from hr01.emp;
     </copy>
     ```
    If you receive similar output as below which means database migration has been successfully completed.
   
    ![Image showing select output from target after migration](./images/lab7-t3-s4-e.png)


Congrats, you have completed ZDM Physical Online Migration Live Lab.

## Acknowledgements
* **Author** - Amalraj Puthenchira, Data Modernisation Black Belt, EMEA Technology Cloud Engineering
* **Last Updated By/Date** - Amalraj Puthenchira, December 2026



