# Lab 02: Enable Bidirectional Access via Iceberg

### Estimated duration: 40 Minutes

## Lab Overview
## Lab Objectives
In this lab, you will be able to complete the following tasks:

- Task 1: Introduction to Iceberg and external DB approach.  
- Task 2: Prepare sample data
- Task 3: Create an Iceberg Table in OneLake

### Task 1: Introduction to Iceberg and external DB approach  
Apache Iceberg is an open table format for huge analytical datasets that enables high performance analytics on open data formats with ACID compliance. Snowflake and Azure both support Iceberg format that enables customers to drastically improve data interoperability, speed of implmentation, and peformance for integrated data lakes.

This guide will take you through the steps of converting public data to Iceberg stored within Fabric OneLake storage. Microsoft Fabric is a unified analytics platform that integrates various data services like data engineering, data science, real-time analytics, and business intelligence into a single environment. It allows users to work across the entire analytics lifecycle, from data ingestion and transformation to advanced analytics and reporting. Fabric brings together key technologies like Power BI, Azure Synapse, and Data Factory under one umbrella for seamless data collaboration and processing. Its low-code/no-code tools, along with cloud-scale capabilities, make it accessible for both technical and non-technical users to build, analyze, and share insights. In this quickstart you will be creating a table using the Iceberg table format in OneLake, which can then be queried from both Snowflake and Fabric services.

#### Prerequisites
familiarity with Snowflake and a Snowflake account
familiarity with Microsoft Fabric and a Fabric workspace
familiarity with Apache Iceberg
#### What You Will Learn
creating an external volumne
using sample data through Snowflake data sharing
creating and populating an Iceberg table managed on OneLake
querying Iceberg from Snowflake and Fabric services
#### What You Will Build
You will create an external volume and table using publicly shared sample data. The table will be in the Apache Iceberg table format, deployed in Azure on OneLake. With a Fabric shortcut you will be able to use the data for power BI reports, or other Fabric workloads.
#### What You will Need
- Creating a trial Snowflake Account
1. In your machine open a new browser.
1. Sign up to link https://signup.snowflake.com/?utm_cta=quickstarts_&_fsi=O3Ea2HmA
1. Give the following details. 
    - First Name:
    - Last Name : 
    - Work email : 
    - Why are you signing up:

1. Then Click continue
    - Company Name:
    - Job Title:
1. Check the read and agree terms.
1. Then Click Get Started.

Fabric Capacity Important: Must be in same region as your Snowflake Account
For the sake of the lab it is best if both platforms have access to the public internet and are not in a virtual network.

### Task 2: Prepare sample data  
In this task we will create database and warehouse in snowflake environment. And then we will create a database for the sample data from a public share in Data Cloud.




### Task 3: Create an Iceberg Table in OneLake 

## Review
In this lab you have completed the following:


### You have successfully completed the exercise. Click Next >> to continue.