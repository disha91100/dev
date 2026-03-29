# Lab 01: Get Started with Fabric Lakehouse

### Estimated duration: 40 Minutes

## Lab Overview
## Lab Objectives
In this lab, you will complete the following tasks:

- Task 1: Overview of Fabric Capacity 
- Task 2: Create Fabric Workspace 
- Task 3: Create Fabric Lakehouse  
- Task 4: Create Fabric Sample Database 

### Task 1: Overview of Fabric Capacity 

In this task, you will confirm that your account has access to Microsoft Fabric capacity. You will also learn how workspaces attach to capacity.


1. Open [https://app.fabric.microsoft.com](https://app.fabric.microsoft.com) in your browser.  
2. Enter your **work or school email ID** and select **Submit**.  
3. Enter your **password**, then select **Sign in**.  
4. If prompted, choose **Yes** to stay signed in.  
5. Complete any required **multi-factor verification** process.  
6. Complete the account setup form:  
   - **Country or region**: Select *United States* (or your actual region).  
   - **Job Title**: Enter *Developer*.  
   - **Business Phone Number**: Provide a valid number.  
   - Select **Get started**.  
7. In the **confirmation details** page, select **Get started** again to complete setup.
1. Once signed in, locate your **profile avatar** in the top-right corner.  
2. Select the avatar to view account options.  
3. Check if a **Fabric trial** option appears:  
   - If you see **Start trial**, select it to enable Fabric for your tenant.  
   - If you already have Fabric enabled, the trial status will be visible.  


### Task 2: Create Fabric Workspace

**workspace** in Microsoft Fabric is a container where you create and manage items such as Lakehouses, Warehouses, Dataflows, and Notebooks. Every workspace must be attached to a capacity (trial or dedicated). In this task, you will create a new workspace that will host all lab artifacts.

1. In the Fabric portal, select **Workspaces (1)** from the left navigation bar.
1. Select  **+ New workspace (2)**.

    ![](Lab1/guide-23up2.png)

1. The **Create a workspace** dialog opens on the right side of the browser.

1. In the **Name** field enter **Snowflake_Fabric_<inject key="DeploymentID" enableCopy="false"></inject>** **(1)**. 

   >**Note**: The user ID will be unique for each user, and the workspace name must also be unique. Ensure that a green check mark with **"This name is available"** appears below the Name field.

1. If you would like, you can enter a **Description** for the workspace. This is an optional field.

1. Expand the **Advanced (2)** section.  

1. Under **License mode**, verify that **Trial (1)** is selected (this is the default option for new users).  
1. Select **Apply (2)** to create the workspace.  

    ![](Lab1/guide-25up2.png)

    >**Note:** If the **Introducing task flows** dialog opens, click on **Got it**.

### Task 3: Create Fabric Lakehouse  
In this task, you will set up the Lakehouse that will contain additional information for our use case and in which you will also make the data from the KQL Database accessible through the lakehouse.

1. To create a **Lakehouse**, first return to your assigned workspace **Snowflake_Fabric_<inject key="DeploymentID" enableCopy="false"></inject>** by clicking on its icon in the left toolbar.

1. Click on the button **+ New Item (1)** in the toolbar and in the pop-in window click on the tile **Lakehouse (2)**.



1. In the dialog **New lakehouse** enter Lakehouse_.<inject key="DeploymentID" enableCopy="false"></inject> **(1)** as name for the new lakehouse. Ensure that the checkbox **Lakehouse schemas (Public Preview)** is not checked. Then click on the button **Create (2)**

    
### Task 4: Create Fabric Sample Database 

After our lakehouse has been created the overview page of the lakehouse will be displayed. Next task we have to accomplish is to load static data into our new lakehouse. To do so please execute the following steps.

1. Click on the button **Get data** in the **toolbar (1)** and select **Upload files (2)** from the dropdown menu.

    ![](media/guide-31up2.png)

1. To **Upload (1)** the two files navigate to `C:\LabFiles` and select the two files **products.csv** and **productcategory.csv** **(2)**. Then click on the button **Open (3)**.

    ![](media/guide-32up2.png)

    >**Note:** To select the two files at once you can just hold the key CTRL while you click the two files.

1. In the popin window **Upload files**, Click on the button **Upload**. Now the files will be uploaded.

    ![](media/image_task10_step03up2.png)

1. To verify that the files have been uploaded successfully, Click on the folder **Files** in the **Explorer** pane. You should see the files in the list **Files** in the right part of the window.

    ![](media/image_task10_step04up2.png)

1. Next, We have to create delta tables in our Lakehouse from the files we uploaded. To do this access the context menu by clicking on the three dots (...). Select **Load to Tables (1)** from the context menu and in the submenu click on **New table (2)**

    ![](media/guide-33up2.png)

1. Retain all default values and click on the button **Load**.

    ![](media/image_task10_step06up2.png)
    >**Note:** This steps have to be executed for the file productcategory.csv as well as for the file product.csv.

1. Ensure that both files **products.csv** and **productcategory.csv** are available as delta tables in your lakehouse. Your lakehouse should look like this:

    ![](media/image_task10_step07up2.png)
    
## Review
In this lab you have completed the following:

### You have successfully completed the exercise. Click Next >> to continue.