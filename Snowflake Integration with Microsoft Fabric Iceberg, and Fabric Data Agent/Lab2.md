# Lab 02: Enable Bidirectional Access via Iceberg

### Estimated duration: 40 Minutes

## Lab Overview
## Lab Objectives
In this lab, you will be able to complete the following tasks:

- Task 1: Introduction to Iceberg and external DB approach.  
- Task 2: Prepare sample data
- Task 3: Create an Iceberg Table in OneLake

### Task 1: Introduction to Iceberg and external DB approach  
## Task 1: Introduction to Iceberg and External DB Approach  

### Overview  
Apache Iceberg is an open table format that supports ACID transactions and high-performance analytics on large datasets. Both Microsoft Fabric and Snowflake support Iceberg, enabling interoperability and shared queries.  
In this task, you will:  
- Create a Snowflake trial account  
- Prepare to store an Iceberg table in Fabric OneLake  
- Enable querying from both Snowflake and Fabric services  

1. Open a browser and go to [Snowflake Sign Up](https://signup.snowflake.com/?utm_cta=quickstarts_&_fsi=O3Ea2HmA).  
2. Enter your details:  
   - **First Name**  
   - **Last Name**  
   - **Work Email**  
   - **Reason for signup**  
3. Select **Continue**, then provide:  
   - **Company Name**  
   - **Job Title**  
4. Accept the terms and select **Get Started**.  
1. Open your email inbox (e.g., Outlook).  
2. Find the **Snowflake activation email** and select **Click to Activate**.  
3. Set up your credentials:  
   - **Username**  
   - **Password** (confirm)  
4. Select **Skip for now** when asked about additional setup.  

> **Note:** Ensure your **Fabric capacity region** matches your **Snowflake account region**. Both Fabric and Snowflake must have public internet access (not restricted to virtual networks).  

## Task 2: Prepare Sample Data  

### Overview  
In this task, you will set up a Snowflake environment for working with Iceberg. You will:  
- Create a warehouse and database for Iceberg tables  
- Create a schema to organize objects  
- Access sample data from Snowflake’s public data share  

1. In the Snowflake console, select **Projects → Workspaces**.  
2. From the dropdown, select **My Workspace**.  
3. Click **New**, name it `Sample Workspace`, and confirm.  
4. Select **Add New → SQL Worksheet**.  
5. Rename the worksheet to `Sample_data.sql` and press **Enter**.  

1. Paste the following SQL into the worksheet editor and run it:  

```sql
-- Use account admin role
USE ROLE accountadmin;

-- Create warehouse for Iceberg workloads
CREATE OR REPLACE WAREHOUSE HOL_WH 
WITH WAREHOUSE_SIZE = 'X-SMALL';

-- Create database and schema for Iceberg
CREATE DATABASE SnowflakeQS;
USE DATABASE SnowflakeQS;

CREATE SCHEMA IcebergTest;
USE SCHEMA IcebergTest;

-- Create database for sample data from public share
CREATE DATABASE SNOWFLAKE_SAMPLE_DATA 
FROM SHARE SFC_SAMPLES.SAMPLE_DATA;

-- Grant PUBLIC role access to the shared sample data
GRANT IMPORTED PRIVILEGES ON DATABASE SNOWFLAKE_SAMPLE_DATA 
TO ROLE PUBLIC;

-- Query sample data
SELECT * 
FROM SNOWFLAKE_SAMPLE_DATA.TPCH_SF1.customer;
```

### Task 3: Create an Iceberg Table in OneLake 

You will need your OneLake Base URL. To find this in Fabric UI:

Go into your Fabric Workspace.
Create a New Item.
Select Lakehouse and name it "snowflakeQS".
In the Explorer, click the elipses next to Files and then Properties.
In the Properties Menu, copy the URL.
Note: You will replace the https:// from the URL with azure:// in the SQL below.
Next you will need your Azure Tenant ID. To find this in Fabric UI:

In the upper right click on the ? for help & support.
At the bottom click About Fabric (note: this might say About Data Engineering or similar depending on your workspace).
Copy the Tenant URL. The Tenant ID is the UUID that follows ctid=
navigate to snowflake Tab
Navigate to your self created workspace and name
Copy this query into Snowflake and fill in the parameters with the collected information.


CREATE OR REPLACE EXTERNAL VOLUME FabricExVol
  STORAGE_LOCATIONS =
    (
      (
        NAME = 'FabricExVol'
        STORAGE_PROVIDER = 'AZURE'
        STORAGE_BASE_URL = 'azure://onelake.dfs.fabric.microsoft.com/<FabricWorkspaceName>>/<FabricLakehouseName>.Lakehouse/Files/'
        AZURE_TENANT_ID = '<Tenant ID>'
      )
    );

Enabling Permissions
Now you need to enable Snowflake permission to access your Fabric workspace.

First run the following in Snowflake:

DESC EXTERNAL VOLUME FabricExVol;
In the output for property_value of the storage location, in the json you will see a AZURE_MULTI_TENANT_APP_NAME. This value is the Service Principal that Snowflake uses to connect to Azure. Copy this value. You can remove the underscore and numbers at the end.

In Fabric, grant the service principal access to your Fabric lakehouse.

From the Fabric settings icon
in tenant setting, Scroll down to Developer settings, 

Select under Service Principals can use Fabric APIs, enable this setting.
Uncheck the box and click enable
Now open your workspace, click Manage access, then click Add people or groups.
Search for the service principal from the previous step.
Add the service principal as a Contributor.

Back in Snowflake, run the following to create the Iceberg table and insert data from the sample dataset.


--Create the Iceberg table in OneLake


 CREATE OR REPLACE ICEBERG TABLE snowflakeQS.ICEBERGTEST.dim_customer (
        C_CUSTKEY STRING,
        C_NAME STRING,
        C_ADDRESS STRING,
        C_NATIONKEY STRING,
        C_PHONE STRING,
        C_ACCTBAL STRING,
        C_MKTSEGMENT STRING,
        C_COMMENT STRING
    )
    EXTERNAL_VOLUME = 'FabricExVol'
    CATALOG = snowflake
    BASE_LOCATION = 'dim_customer';

--Insert sample data
INSERT INTO SnowflakeQS.ICEBERGTEST.dim_customer
    SELECT top 500 * FROM SNOWFLAKE_SAMPLE_DATA.TPCH_SF1.customer;

--Query the Iceberg table from Snowflake
Select * from SnowflakeQS.ICEBERGTEST.dim_customer

## Task 3: Create Iceberg Table in OneLake  

1. Go into your **Fabric Workspace**  
2. Create a **New Item**  
3. Select **Lakehouse** and name it `snowflakeQS`  
4. In the Explorer, click the **ellipses** next to Files → Properties  
5. Copy the **URL** from Properties and replace `https://` with `azure://` for use in SQL  
6. In Fabric UI, click the **? (Help & Support)** → About Fabric  
7. Copy the **Tenant URL** and extract the **Tenant ID** from `ctid=`  
8. Navigate to the **Snowflake tab**  
9. Navigate to your self-created **workspace**  
10. Open **SQL worksheet** and paste the following query, replacing placeholders:  

```sql
CREATE OR REPLACE EXTERNAL VOLUME FabricExVol
  STORAGE_LOCATIONS =
    (
      (
        NAME = 'FabricExVol'
        STORAGE_PROVIDER = 'AZURE'
        STORAGE_BASE_URL = 'azure://onelake.dfs.fabric.microsoft.com/<FabricWorkspaceName>/<FabricLakehouseName>.Lakehouse/Files/'
        AZURE_TENANT_ID = '<Tenant ID>'
      )
    );
```
1. Run DESC EXTERNAL VOLUME FabricExVol; in Snowflake and copy AZURE_MULTI_TENANT_APP_NAME

1. In Fabric, go to Settings → Tenant settings → Developer settings

1. Enable Service principals can use Fabric APIs

1. Open your workspace → Manage access → Add people or groups

1. Add the Service Principal as Contributor

1. In Snowflake, create the Iceberg table:
```sql
CREATE OR REPLACE ICEBERG TABLE snowflakeQS.ICEBERGTEST.dim_customer (
        C_CUSTKEY STRING,
        C_NAME STRING,
        C_ADDRESS STRING,
        C_NATIONKEY STRING,
        C_PHONE STRING,
        C_ACCTBAL STRING,
        C_MKTSEGMENT STRING,
        C_COMMENT STRING
    )
    EXTERNAL_VOLUME = 'FabricExVol'
    CATALOG = snowflake
    BASE_LOCATION = 'dim_customer';
```
1. Insert sample data:
```sql
INSERT INTO SnowflakeQS.ICEBERGTEST.dim_customer
    SELECT TOP 500 * 
    FROM SNOWFLAKE_SAMPLE_DATA.TPCH_SF1.customer;
```
1. Query the Iceberg table from Snowflake:

SELECT * FROM SnowflakeQS.ICEBERGTEST.dim_customer;



## Review
In this lab you have completed the following:


### You have successfully completed the exercise. Click Next >> to continue.