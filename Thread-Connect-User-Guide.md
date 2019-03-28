# ThreadConnect User Guide

This guide contains information on how to get started using ThreadConnect (TC), from first starting out to more advanced topics on building complex data integrations. 
<br/>

### Table of Contents
<details><summary>ThreadConnect Overview</summary>

<!-- [ThreadConnect Overview](#thread-connect-overview) -->
- [What is TC](#what-is-tc)
- [What is TC Used For](#what-is-tc-used-for)
- [Why Use TC](#why-use-tc)
</details>

<details><summary>Where to Get Help</summary>

<!-- [Where to Get Help](#where-to-get-help) -->
- [Supporting Documentation](#supporting-documentation)
- [Predix Support](#predix-support)
- [ThreadConnect Team](#thread-connect-team)
</details>

<details><summary>Getting Started</summary>

<!-- [Getting Started](#getting-started) -->
- [Subscribing to the Service](#subscribing-to-the-service)
- [Accessing the Canvas UI](#accessing-the-canvas-ui)
- [Navigating the UI](#navigating-the-ui)
</details>	

<details><summary>Setting Up Users and Permissions</summary>

<!-- [Setting Up Users and Permissions](#setting-up-users-and-permissions) -->
- [Managing Users](#managing-users)
- [User Groups](#user-groups)
- [Managing Permissions](#managing-permissions)
- [Global Level Policies](#global-level-policies)
- [Component Level Policies](#component-level-policies)
</details>

<details><summary>Developing with ThreadConnect</summary>

<!-- [Developing with ThreadConnect](#developing-with-threadconnect) -->
- [Process Groups](#process-groups)
- [Templates](#templates)
- [Processors](#processors)
- [Controller Services](#controller-services)
- [File Resources](#file-resources)
- [Starting and Stopping Data Flows](#starting-and-stopping-data-flows)
- [Exposing a Web API](#exposing-a-web-api)
- [Connecting to External Systems](#connecting-to-external-systems)
- [Enterprise Connect](#enterprise-connect)
- [ThreadConnect Custom Extensions](#thread-connect-custom-extensions)
- [Setting Up Registry](#setting-up-registry)
    - [Versioning Data Flows](#versioning-data-flows)
- [Trying Out Examples](#trying-out-examples)
</details>

<details><summary>Common Issues</summary>

<!-- [Common Issues](#common-issues) -->
- [Troubleshooting](#troubleshooting)
- [Frequently Asked Questions](#frequently-asked-questions)
</details>

<details><summary>Release Notes</summary>

<!-- [Release Notes](#release-notes) -->
- [Q3 2018](#q3-2018)
</details>

<br/><hr/><br/>

# ThreadConnect Overview
## What is TC
ThreadConnect (TC) is a containerized, elastic, fully managed, advanced Integration  (IPaas) on the Predix Container Service (PCS) cloud that helps build, deploy, maintain, and monitor complex and data intensive integrations for a wide variety of commonly used data sources across Enterprises.

As of now, the ThreadConnect Integration Platform as a Service (IPaaS) is available to all Predix Customers which was previously only available to the GE internal customers during the Beta release.

## What is TC Used For
Use ThreadConnect to build seamless data integrations within minutes using drag-and-drop configurable connectors and processors. Reduce development time, abstract the complexity of end-point connectivity, and eliminate the operational overhead of monitoring with elastic and auto-scaled in a containerized Infrastructure.

User-friendly UI with its purpose-built, write-ahead log and content repository lets you design flows and run-time environments visually with horizontal scaling, guaranteed delivery, and resiliency built-in, out-of-the-box, and in real time.

Additional Features and Benefits 
 
- Connect to various ERPs using connectors that can communicate natively and are easy to configure
- Serverless architecture with Elastic/Auto-Scaling support various workloads.
- Provide a simple data mapping capability for faster development.
- Build a flow using drag-and-drop of processors and chain the processors and connectors
- Consume change data-capture events through messaging connectors and pub-sub events or topics
- Get full resiliency capability to reprocess messages in addition to guaranteed delivery
- Set up fine grain policy control and provide or consume APIs in a secure way
- Transform and orchestrate flows between different system end points
- Manage latency, throughput, and loss tolerance with the fine-grained flow-specific configuration and QoS. 
- The content repository design provides a rolling buffer of history. Data is removed only as it ages or as space is needed, then it scales out by clustering many nodes together. 
- System-to-system security at every point in a data-flow offers secure exchange through the use of protocols with encryption, such as 2-way SSL. 

## Why Use TC
TC service can be used by any customers who need to integrate between disparate systems, across firewalls, and manage data across through these end points. There are number of Predix applications or services that need data from on premise systems or vice-versa in real-time. Instead of every application trying to integrate on its own, ThreadConnect abstracts the complexity of connectivity and provides reusable APIs to integrate Predix applications to on-premise Enterprise ERP systems. The out-of-the-box ThreadConnect has native connectors that can exchange real-time data natively using different protocols. Data flows in ThreadConnect can be  orchestrated by context-based routing and orchestration using reusable canonical models that are Industry standard.

<br/>
<a href="#top">Back to Top</a>
<hr/><br/>

# Where to Get Help

### Supporting Documentation
_No content at this time._

### Predix Support
_No content at this time._

### Thread Connect Team
Contact <DigitalConnectThreadConnectTeam@ge.com> with questions and concerns.

<br/>
<a href="#top">Back to Top</a>
<hr/><br/>


# Getting Started

### Prerequisites
1. Predix Account (Org and Space) created 
2. Cloud Foundry CLI installed


## Subscribing to the Service
Once the prerequisites are met, you should be able to subscribe to the Thread Connect service via the Cloud Foundry CLI. The following steps should be followed to subscribe to the service:
1. View the TC service in the Marketplace: `cf marketplace`
2. Review the plans for TC, chose the one you want, and create a service instance: `cf create-service threadconnect <plan-you-want> <name-it>`
3. Wait for the service to create. View the status of creation and details for the service: `cf service <what-you-named-it>`
4. Once the instance is created, create a service key for the service: `cf create-service-key <your-service> <your-service-key>`
5. View the service key to get the service instance VCAP details: `cf service-key <your-service> <your-service-key>`

From step 5, you should see output similar to the following:
```json
{
 "Admin_Password": "Fui5CuOpmIHcS9okI2T8ibc4g",
 "Admin_Username": "tcadmin",
 "TC-API": "https://d03922cd-a7ce-4450-8330-aa1ccf2ee495-thread-connect.run.pcs.aws-usw02-dev.ice.predix.io/api/{1..10}",
 "TC-CA-TOKEN": "WjHkq5MlV6VKZ7eRW9QnP9Qyt",
 "TC-REGISTRY-URL": "https://activate-thread-connect.run.pcs.aws-usw02-dev.ice.predix.io/v1beta/registry/d03922cd-a7ce-4450-8330-aa1ccf2ee495",
 "TC-UI": "https://d03922cd-a7ce-4450-8330-aa1ccf2ee495-thread-connect.run.pcs.aws-usw02-dev.ice.predix.io/nifi/"
}
```

With the above information you have full access to the service instance, including accessing the application UI. 


## Accessing the Canvas UI
Once you have successfully created a TC service instance and created a service key to obtain the service instance info, you can access the UI for the service by copying the `TC-UI` link from the output. Example URL that you should see in your service key output is shown above. Paste the URL into the browser bar and you should be directed to the Thread Connect login screen.

![TC Login Screen](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc-login.jpeg)

The credentials for logging in as the root admin user are provided in the VCAP's that the UI URL was obtained from. Use the `Admin_Username` value for the User and the `Admin_Password` value for the Password. 


```
Note about the Root Admin User: the values for the provided Admin user cannot be changed at any time during subscription to the service. Do not share this information with anyone other than the Subscriber to the service. This user has full root privileges to the Thread Connect application and is the only account that has the ability to set up additional users and permissions. 
```


Upon successful login, you will be redirected to the "Canvas UI" which is the main UI for the Thread Connect application. The UI will be referenced as the "Canvas" interchangably with the "UI" throughout the documentation.


## Navigating the UI
The Thread Connect UI is made up of multiple menus and toolbars each of which serving different purposes. When logging for the first time, many of the available options will be greyed at as Users and Permissions has not been set up yet. The reason behind this is to give the least amount of access to start and then add access as needed. Just enough access is provided at first to create the additional access that is needed for using the platform. 

![TC Canvas UI](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc-canvas.jpeg)

The image above is a screen capture of the Canvas UI when logging in for the first time. The top level toolbar at the top of the Canvas is greyed out and cannot be used until the appropriate permissions have been set up. 

Below is an image with the details of each of the components on the canvas as described in the [Apache NiFi User Guide](https://nifi.apache.org/docs/nifi-docs/html/user-guide.html#User_Interface). The images shown below are of a base Apache NiFi installation and are also available within the Apache NiFi User Guide. 


![TC Canvas UI](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc-canvas-details.png)
![TC Canvas UI](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc-canvas-details-contd.png)


- The top of the Canvas contains the Components toolbar for building integrations.
- Just under the Components toolbar is the Status bar which gives an overview of the entire application including cluster information.
- The top right of the Canvas shows the current logged in User with a `LOG OUT` link below the username.
- The top right also has the Global Menu (hamburger menu icon)
- The middle of the Canvas which looks like grid paper is the Canvas where integrations will be built. 
- The left side of the Canvas has two additional operator modules. The Navigation palette and the Operate palette. 
- The Naviagtion palette is help navigating the Canvas (Zoom In/Out, etc).
- The Operate palette provides Process Group and Processor Level operations (Start, Stop, Configure, etc).
- The bottom of the Canvas has breadcrumbs links to show where you are when nested within sub process groups.

Additional information on the Canvas UI and specific details can be found within the [Apache NiFi documentation](https://nifi.apache.org/docs/nifi-docs/html/user-guide.html).


<br/>
<a href="#top">Back to Top</a>
<hr/><br/>


# Setting Up Users and Permissions
When first logging into the Canvas for the first time, much of the functionality is disabled by default. To enable all of the functionality needed, Users and Permissions will need to be set up. There are two key concepts with regard to Users and Permissions: Authentication (AuthN) and Authorization (AuthZ). Setting up Users is a two-step process for the time being. Future work is planned to stremline this. There are suggested patterns for setting up Users and Permissions which are suggested in this section. However, what works for one User might not be the best for the next. The key will be to understand how Users and Permissions work within Thread Connect and determine what will work best for your use case. 

## Managing Users
Managing users is a two step process. To add a new user to the system, you need to log out first, and then navigate to the `Manage Users` link which is available at the Login Page. 

![TC Login](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/tc-login.jpeg)

You will be redirected to the Admin Log In screen which will prompt for Admin credentials. The Admin Username and Password provided at service creation time must be used for this process.

![TC Admin Login](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/tc-admin-login.jpeg)

Upon successful login to the Admin Log In page, you will be directed to the Manage Users screen. To add a new User, click on the Add User icon button on the right and provide the details for that user. 


![Manage Users Dialog](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/add-user-dialog.jpeg)
![Manage Users Screen](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/manage-users.jpeg)

When you are finished adding the user(s), click the done button which will redirect you to main Thread Connect login screen. This is the first step in adding a user. As mentioned above, there are two concepts; authentication and authorization. Users are currently separated by this concept such that you will have to add a user to the authentication module (step 1) and then you will need to add the user to the authorization module (step 2).

After adding the user(s) and being redirected to the regular log in screen, log back in as the admin user. Step 2 in the process will be to add the user(s) via the Global Menu by clicking the Global Menu (hamburger menu) on the top right of the Canvas, and then selecting the Users menu option. 

![Global Menu](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/global-menu.jpeg)

```
NOTE: There should be at least 2 users that exist at first. These are system users that should not be modified. Modification of these users will cause the application to become unusable. **Do not edit the Admin user or any users that start with "CN"**
```

**Below is a screen capture of an example of the users that will be pre-existing that should not be modified:**

![Initial Users](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/initial-users.jpeg)

To add the new user(s), click on the add user icon button on the right side of the grid list and enter in the user name as it was entered in step one. The username must match exactly. Click OK when finished adding the username. 

```
NOTE: as a best practice and for easier user management, especially when assigning permissions to components, it is best to create User Groups first. Then when adding new users, you will create the new user as described above, but also assign the user to a group at creation time. See the User Groups section for details on creating User Groups. 
```

![Add New User](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/add-new-user-step2.jpeg)

If User Groups have already been created prior to adding the new user, you can assign the new user to a group during user creation. The inverse is the same for when creating user groups. During the creation of a user group, you can assign any existing users to that group at creation time. 

![Add New User with Group](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/add-user-with-group.jpeg)

Once the user has been added, permissions (authorization) will need to be added for the user before they are able to view the Canvas. See [Managing Permissions](#managing-permissions) for details. 

### Remediation
* Unlocking Users
#### Unlocking Users
TC implements account lockout mechanism which prevents mitigate brute force passwords guessing attacks that can potentially harm system when a malicious user gets access. To avoid this, User Accounts are locked after 5 unsuccessful login attempts and can only be unlocked by an administrator (manually).

![User Locked](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/user-locked.png))

To unlock a user, the administrator will click on ![Lock Icon](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/user-lock-icon.png) button

![Unlock User](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/unlock-user.png)

Similarly, the administrator can delete a user account (![Delete User](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/delete-icon.png)) or edit passwords for user (![edit icon](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/edit-icon.png))

## User Groups
User Groups provide a way to group users into logical units for managing permissions. Permissions can be assigned at both the Global Scope and the Component Scope for granular authorization. Example groups that are common are:
- Admin Group
- Developer Group
- ReadOnly Group
- Business-X Group (when co-developing data flows for different engagements that should be segregated)
- Lead Group
- Feature-X Group (same principle as the Business-X Group)

A guiding path for creating groups is to create groups that represent the users that will have access to the system. Are the users that should have full unlimited access? Are there users that should only see certain pieces of the system? Is there development taking place that only specific users should be able to modify? These are some of the questions that should be asked before starting to create users for the system. Try to create at least 2 User Groups that make sense prior to adding users. This will simplify the process of assigning permissions as you move forward with Thread Connect. 

Creating a new User Group is the same as creating a new user, only it doesn't require a two step process. User Groups can be created directly from the Global Menu on the Canvas, under the Users menu option. Click the add new user icon button, type in a name for the user group, and select the Group radio button. You can assign users that have already been created at this time by selecting the users from the list that will be present in the Add User dialog. Select the OK button when you are finished. 

![Add New Group](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/add-new-group.jpeg)

To edit User Groups, select the pencil icon button from the grid that is in line with the User Group you want to edit. Make the needed changes and the select the OK button when finished. 


## Managing Permissions
Once Users have been created to log in to the system (authentication), Permissions need to be added to allow the user(s) to perform actions within the system (authorization). This is managed at both the Global Scope as well as the Component Scope. The permissions icon is the little key icon. Wherever you see the little key icon, it is an indicator that permimssions can be configured. When setting up new Users, Permissions need to be configured at the Global Scope to grant permission for the User to "view" the Canvas. These permissions are automatically granted to the Initial Admin User, but any other User that is created will need to have these permissions configured. For additional and in-depth information on Permissions, please see the [Apache NiFi User Guide](https://nifi.apache.org/docs/nifi-docs/html/user-guide.html#UI-with-multi-tenant-authorization) section on Multi-Tenant Authorizations. There you will find detailed information on each of the authorizations that can be granted.

When adding a new User, the new User must be added to the "view the UI" policy at the Global Scope to be able to log in and see the Canvas. If the user does not have permission to "view the UI" they will see an error when logging in, requesting that they contact their system administrator. This is where using User Groups for policy management comes in handy where Permission policies can be set up for User Groups, and then new Users can just be added to the Group to have a standard set of Policies. The tables below list each of the Policies that are available with a description of that policy. 

When first getting started, it is best to do a little testing to fully grasp the Thread Connect Permissions and Policies concept. Below are a couple of examples (screen captures) to show different user view based on the permissions that are set. 

Example:
Users and Groups that are currently set up: Admin-Group and Developer-Group. Each Group has one User. 

![Admin Group](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/admin-group.jpeg)
![Developer Group](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/developer-group.jpeg)

The Currently set Global Scope polices for "view the UI":

![Global Scope Example](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/global-scope-example.jpeg)

Admin User view of the interface when logged in:

![Admin View Example](https://github.com/thread-Connect/tc-wiki/blob/master/docs/img/admin-view-example.jpeg)

Developer User view of the interface when logged in:

![Developer View Example](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/developer-view-example.jpeg)

The Currently set Component Level polices for the two process groups on the Canvas:

![Admin PG Policies](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/admin-pg-policies.jpeg)
![Developer PG Policies](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/developer-pg-policies.jpeg)

Becuase the Developer-Group only has permissions to see the Developer-Process-Group, any members of the Developer-Group cannot see any of the details of the Admin-Process-Group component. They are able to see that a component is there, but they cannot see any of the details of that process group (or anything within the process group at any depth level). Because the Admin-Group has permissions to both Process Groups, any member of that group has the ability to see any details within both process groups. 

This is only an example of one policy (view the component). The tables below describe each of the policies that are available for both the Global and the Component level scopes. This example should give a glimpse into how policies can be used to manage access within the canvas between users. 

## Global Level Policies
Policy | Privilege
-------|----------
view the UI | Allows users to view the UI
access the controller | Allows users to view and modify the controller including reporting tasks, Controller Services, and nodes in the cluster
query provenance | Allows users to submit a provenance search and request even lineage
access restricted components | Allows users to create/modify restricted components assuming other permissions are sufficient. The restricted components may indicate which specific permissions are required. Permissions can be granted for specific restrictions or be granted regardless of restrictions. If permission is granted regardless of restrictions, the user can create/modify all restricted components.
access all policies | Allows users to view and modify the policies for all components
access users/groups | Allows users view and modify the users and user groups
retrieve site-to-site details | Allows other NiFi instances to retrieve Site-To-Site details
view system diagnostics | Allows users to view System Diagnostics
proxy user requests | Allows proxy machines to send requests on the behalf of others
access counters | Allows users to view and modify counters


## Component Level Policies
Policy | Privilege
-------|----------
view the component | Allows users to view component configuration details
modify the component | Allows users to modify component configuration details
view the data | Allows users to view metadata and content for this component through provenance data and flowfile queues in outbound connection
modify the data | Allows users to empty flowfile queues in outbound connections and to submit replays
view the policies | Allows users to view the list of users who can view and modify a component
modify the policies | Allows users to modify the list of users who can view and modify a component
retrieve data via site-to-site | Allows a port to receive data from NiFi instances
send data via site-to-site | Allows a port to send data from NiFi instances


<br/>
<a href="#top">Back to Top</a>
<hr/><br/>

# Developing with ThreadConnect
<br/>

## Process Groups
When a dataflow becomes complex, it often is beneficial to reason about the DataFlow at a higher, more abstract level. ThreadConnect allows multiple components, such as Processors, to be grouped together into a Process Group. The Process Group provides a mechanism for grouping components together into a logical construct in order to organize the DataFlow in a way that makes it more understandable from a higher level. The following image highlights the different elements that make up the anatomy of a Process Group:

![process group](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/process-group.png)

The Process Group consists of the following elements:

**Name**: This is the user-defined name of the Process Group. This name is set when the Process Group is added to the canvas. The name can later by changed by right-clicking on the Process Group and clicking the "Configure" menu option. In this example, the name of the Process Group is "Process Group ABC."

**Bulletin Indicator**: When a child component of a Process Group emits a bulletin, that bulletin is propagated to the component’s parent Process Group, as well. When any component has an active Bulletin, this indicator will appear, allowing the user to hover over the icon with the mouse to see the Bulletin.

**Active Tasks**: The number of tasks that are currently executing by the components within this Process Group. Here, we can see that the Process Group is currently performing two tasks. If the ThreadConnect instance is clustered, this value represents the number of tasks that are currently executing across all nodes in the cluster.

**Statistics**: Process Groups provide statistics about the amount of data that has been processed by the Process Group in the past 5 minutes as well as the amount of data currently enqueued within the Process Group. The following elements comprise the "Statistics" portion of a Process Group:

**Queued**: The number of FlowFiles currently enqueued within the Process Group. This field is represented as <count> (<size>) where <count> is the number of FlowFiles that are currently enqueued in the Process Group and <size> is the total size of those FlowFiles' content. In this example, the Process Group currently has 26 FlowFiles enqueued with a total size of 12.7 megabytes (MB).

* In: The number of FlowFiles that have been transferred into the Process Group through all of its Input Ports over the past 5 minutes. This field is represented as <count> / <size> → <ports> where <count> is the number of FlowFiles that have entered the Process Group in the past 5 minutes, <size> is the total size of those FlowFiles' content and <ports> is the number of Input Ports. In this example, 8 FlowFiles have entered the Process Group with a total size of 800 KB and two Input Ports exist.

* Read/Write: The total size of the FlowFile content that the components within the Process Group have read from disk and written to disk. This provides valuable information about the I/O performance that this Process Group requires. In this example, we see that in the past five minutes, components within this Process Group have read 14.72 MB of the FlowFile content and have written 14.8 MB.

* Out: The number of FlowFiles that have been transferred out of the Process Group through its Output Ports over the past 5 minutes. This field is represented as <ports> → <count> (<size>) where <ports> is the number of Output Ports, <count> is the number of FlowFiles that have exited the Process Group in the past 5 minutes and <size> is the total size of those FlowFiles' content. In this example, there are three Output Ports, 16 FlowFiles have exited the Process Group and their total size is 78.57 KB.

**Component Counts**: The Component Counts element provides information about how many components of each type exist within the Process Group. The following provides information about each of these icons and their meanings:

![transmitting ports](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/transmitting-ports.png)**Transmitting Ports**: The number of Remote Process Group Ports that currently are configured to transmit data to remote instances of ThreadConnect or pull data from remote instances of ThreadConnect.

![non transmitting ports](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/non-transmitting-ports) **Non-Transmitting Ports**: The number of Remote Process Group Ports that are currently connected to components within this Process Group but currently have their transmission disabled.

![component running](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/component-run-icon.png)**Components**: The number of Processors, Input Ports, and Output Ports that are currently running within this Process Group.

![component stopped](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/component-stop-icon.png) **Stopped Components**: The number of Processors, Input Ports, and Output Ports that are currently not running but are valid and enabled. These components are ready to be started.

![invalid component](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/invalid-component.png) **Invalid Components**: The number of Processors, Input Ports, and Output Ports that are enabled but are currently not in a valid state. This may be due to misconfigured properties or missing Relationships.

![disabled component](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/disabled-component.jpeg)**Disabled Components**: The number of Processors, Input Ports, and Output Ports that are currently disabled. These components may or may not be valid. If the Process Group is started, these components will not cause any errors but will not be started.

**Version State Counts**: The Version State Counts element provides information about how many versioned process groups are within the Process Group.

**Comments**: When the Process Group is added to the canvas, the user is given the option of specifying Comments in order to provide information about the Process Group. The comments can later be changed by right-clicking on the Process Group and clicking the "Configure" menu option.

Right click the Process Group to know more operations that can be perform with Process Group.

<br/>
Back to <a href="#top">Top</a> | <a href="#process-groups">Section Top</a>

## Templates
Users have the ability very large and complex DataFlows using ThreadConnect. This is achieved by using the basic components: Processor, Funnel, Input/Output Port, Process Group, and Remote Process Group. These can be thought of as the most basic building blocks for constructing a DataFlow. At times, though, using these small building blocks can become tedious if the same logic needs to be repeated several times.

To solve this issue, ThreadConnect provides the concept of a Template. A Template is a way of combining these basic building blocks into larger building blocks. Once a DataFlow has been created, parts of it can be formed into a Template. This Template can then be dragged onto the canvas, or can be exported as an XML file and shared with others. Templates received from others can then be imported into an instance of ThreadConnect and dragged onto the canvas.

### Creating a Template
To create a Template, select the components that are to be a part of the template, and then click the "Create Template" ![create template icon](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/create-template-icon.png) button in the Operate Palette (Sits on left side of the screen).

![create template menu](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/create-template-menu.png)

After clicking this button, the user is prompted to provide a name and an optional description for the template. Each template must have a unique name. After entering the name and optional description, clicking the Create button will generate the template and notify the user that the template was successfully created, or provide an appropriate error message if unable to create the template for some reason.

![create template dialog](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/create-template-dialog.jpeg)

**Note**: It is important to note that if any Processor that is Templated has a sensitive property (such as a password), the value of that sensitive property is not included in the Template. As a result, when dragging the Template onto the canvas, newly created Processors may not be valid if they are missing values for their sensitive properties. Additionally, any Connection that was selected when making the Template is not included in the Template if either the source or the destination of the Connection is not also included in the Template.

### Importing a Template
After receiving a Template that has been exported from another ThreadConnect instance, the first step needed to use the template is to import the template into this instance of ThreadConnect. You may import templates into any Process Group where you have the appropriate authorization.

From Operate Palette, click the "Upload Template" ![upload template icon](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/upload-template-icon.jpeg) button . This will display the Upload Template dialog.

![upload template dialog](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/upload-template-dialog.png)

Click the find icon and use the File Selection dialog to choose while template file to upload. Select the file and click Open. Clicking the "Upload" button will attempt to import the Template into this instance of ThreadConnect. The Upload Template dialog will update to show "Success" or an error message if there was a problem importing the template.

![upload template success dialog](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/upload-template-success-dialog.png)

### Instantiating a Template
Once the Template has been created or imported , it is ready to be instantiated, or added to the canvas. This is accomplished by dragging the Template icon ![instantiate template icon](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/instantiate-template-icon.png) from the Component Toolbar onto the canvas.

This will present the dialog to choose which Template to add to the canvas. After choosing the Template to add, simply click the "Add" button. The Template will be added to the canvas with the upper-left hand side of the Template being placed wherever the user dropped the Template icon.

![instantiate template](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/instantiate-template.png)

This leaves the content of the newly instantiated Template selected. If there was a mistake, and this Template is no longer wanted, it may be deleted.

ThreadConnect Template provides a very simple mechanism for sharing parts of DataFlow with others. You can select Templates from the Global Menu to open a dialog that displays all of the Templates that are currently available, filter the templates to see only those of interest, export, and delete Templates.

![global menu template](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/global-menu-template.png)

### Exporting a Template
Once a Template has been created, it can be shared with others in the Template Management page. To export a Template, locate the Template in the table. The Filter in the top-right corner can be used to help find the appropriate Template if several are available. The click the Export or download button 

![download template](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/download-template.png)

### Removing a Template
Once it is decided that a Template is no longer needed, it can be easily removed from the Template Management page. To delete a Template, locate it in the table (the Filter in the top-right corner may be used to find the appropriate Template if several are available) and click the Delete button ![delete icon](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/delete-icon.png). This will prompt for confirmation. After confirming the deletion, the Template will be removed from this table and will no longer be available to add to the canvas.

### Assigning Policies to a Template
User can give access to whom this Template by creating policies such as view, modify , delete etc. Click on policies icon ![policy icon](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/policy-icon.png) to assign policies

<br/>
Back to <a href="#top">Top</a> | <a href="#templates">Section Top</a>

## Processors
The Processor is the component that is used to listen for incoming data, pull data from external sources and publish data to external sources. In addition to working with data, it can perform the execution of data routing and data transformation in a given unit of work which results in either commit or rollback. The Processor is the basic building block used to comprise a dataflow.

Processors can operate on zero or more FlowFiles which represents a single piece of data in ThreadConnect. A FlowFile is made up of two components such as FlowFile Attributes and FlowFile Content. Attributes provide information or context about the data and are made up of key-value pairs. Content is the actual data represented by the FlowFile. Processors have access to attributes and content stream of a given FlowFile.

Every Processor has zero or more Relationships defined for it. These Relationships are named to indicate the result of processing a FlowFile. After a Processor has finished processing a FlowFile, it will route (or "transfer") the FlowFile to one of the Relationships.

Thread Connect has many different types of Processors including extensions to existing standard Processors. Extensions are custom Processors created by developers of Thread Connect. Following is the list of existing custom Processors
* ExecuteBAPI
* GetIDOC
* PostIDOC
* ExecutePLSQL
* PublishAQ
* ConsumeAQ
* PredixEventHubPublish
* PredixEventHubSubscribe
* GE_SCon_ConversionUtility
* ThreadConnectMapper

### Adding Processor to the Canvas
When a Processor is dragged onto the canvas, the user is presented with a dialog to choose which type of Processor to use:

![processors list](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/processors-list.png)

In the top-right corner, the user is able to filter the list based on the Processor Type or the Tags associated with a Processor. These Tags are used in this dialog for filtering and are displayed on the left-hand side in the Tag cloud. Clicking a Tag in the cloud will filter the available Processors to only those that ontain that Tag. If multiple Tags are selected, only those Processors that contain all of those Tags are shown. For example, if we want to show only those Processors that allow us to ingest data via HTTP, we can select both the `hadoop` Tag and the `ingest` Tag

![processor search](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/processor-search.png)

Clicking the Add button or double-clicking on a Processor Type will add the selected Processor to the canvas at the location that it was dropped.

### Configuring a Processor
Once a Processor has been dragged onto the Canvas, it is ready to configure. This is done by right-clicking on the Processor and clicking the `Configure...` option from the context menu. The configuration dialog is opened with four different tabs, each of which is discussed below. Once you have finished configuring the Processor, you can apply the changes by clicking the Apply button or cancel all changes by clicking the Cancel button.

#### Settings Tab
The first tab in the Processor Configuration dialog is the Settings tab:

![processor configuration dialog](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/processor-configuration-dialog.png)

This tab contains several different configuration items. The name of a Processor by default is the same as the Processor type. Next to the Processor Name is a checkbox, indicating whether the Processor is Enabled. When a Processor is added to the graph, it is enabled. If the Processor is disabled, it cannot be started.

Below the Name configuration, the Processor’s unique identifier is displayed along with the Processor’s type. These values cannot be modified.

Next are two dialogues for configuring `Penalty duration` and `Yield duration`. During the normal course of processing a piece of data (a FlowFile), an event may occur that indicates that the data cannot be processed at this time but the data may be processable at a later time. When this occurs, the Processor may choose to Penalize the FlowFile. This will prevent the FlowFile from being Processed for some period of time. For example, if the Processor is to push the data to a remote service, but the remote service already has a file with the same name as the filename that the Processor is specifying, the Processor may penalize the FlowFile. The default value is 30 seconds.

Similarly, the Processor may determine that some situation exists such that the Processor can no longer make any progress, regardless of the data that it is processing. For example, if a Processor is to push data to a remote service and that service is not responding, the Processor cannot make any progress. As a result, the Processor should `yield`, which will prevent the Processor from being scheduled to run for some period of time. That period of time is specified by setting the `Yield duration`. The default value is 1 second.

The last configurable option on the left-hand side of the Settings tab is the Bulletin level. Whenever the Processor writes to its log, the Processor also will generate a Bulletin. This setting indicates the lowest level of Bulletin that should be shown in the User Interface. By default, the Bulletin level is s`et to WARN, which means it will display all warning and error-level bulletins

The right-hand side of the Settings tab contains an `Auto-terminate relationships` section. Each of the Relationships that is defined by the Processor is listed here, along with its description. In order for a Processor to be considered valid and able to run, each Relationship defined by the Processor must be either connected to a downstream component or auto-terminated. If a Relationship is auto-terminated, any FlowFile that is routed to that Relationship will be removed from the flow and its processing considered complete. Any Relationship that is already connected to a downstream component cannot be auto-terminated. The Relationship must first be removed from any Connection that uses it. Additionally, for any Relationship that is selected to be auto-terminated, the auto-termination status will be cleared (turned off) if the Relationship is added to a Connection.

#### Scheduling Tab
The second tab in the Processor Configuration dialog is the Scheduling Tab:

![processor scheduling tab](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/processor-scheduling-tab.png)

The first configuration option is the Scheduling Strategy. There are three options for scheduling components:

Timer driven: This is the default mode. The Processor will be scheduled to run on a regular interval. The interval at which the Processor is run is defined by the ‘Run schedule’ option (see below).

Event driven: When this mode is selected, the Processor will be triggered to run by an event, and that event occurs when FlowFiles enter Connections feeding this Processor. This mode is currently considered experimental and is not supported by all Processors. When this mode is selected, the ‘Run schedule’ option is not configurable, as the Processor is not triggered to run periodically but as the result of an event. Additionally, this is the only mode for which the ‘Concurrent tasks’ option can be set to 0. In this case, the number of threads is limited only by the size of the Event-Driven Thread Pool that the administrator has configured.

CRON driven: When using the CRON driven scheduling mode, the Processor is scheduled to run periodically, similar to the Timer driven scheduling mode. However, the CRON driven mode provides significantly more flexibility at the expense of increasing the complexity of the configuration. This value is made up of six fields, each separated by a space. These fields include:
* Seconds
* Minutes
* Hours
* Day of Month
* Month
* Day of Week
* Year

The value for each of these fields should be a number, range, or increment. Range here refers to a syntax of <number>-<number>. For example,the Seconds field could be set to 0-30, meaning that the Processor should only be scheduled if the time is 0 to 30 seconds after the minute. Additionally, a value of * indicates that all values are valid for this field. Multiple values can also be entered using a , as a separator: 0,5,10,15,30. An increment is written as <start value>/<increment>. For example, settings a value of 0/10 for the seconds fields means that valid values are 0, 10, 20, 30, 40, and 50. However, if we change this to 5/10, valid values become 5, 15, 25, 35, 45, and 55

For the Month field, valid values are 1 (January) through 12 (December).

For the Day of Week field, valid values are 1 (Sunday) through 7 (Saturday). Additionally, a value of L may be appended to one of these values to indicate the last occurrence of this day in the month. For example, 1L can be used to indicate the last Monday of the month.

Next, the Scheduling Tab provides a configuration option named `Concurrent tasks`. This controls how many threads the Processor will use. Said a different way, this controls how many FlowFiles should be processed by this Processor at the same time. Increasing this value will typically allow the Processor to handle more data in the same amount of time. However, it does this by using system resources that then are not usable by other Processors. This essentially provides a relative weighting of Processors — it controls how much of the system’s resources should be allocated to this Processor instead of other Processors. This field is available for most Processors. There are, however, some types of Processors that can only be scheduled with a single Concurrent task.

The `Run schedule` dictates how often the Processor should be scheduled to run. The valid values for this field depend on the selected Scheduling Strategy (see above). If using the Event driven Scheduling Strategy, this field is not available. When using the Timer driven Scheduling Strategy, this value is a time duration specified by a number followed by a time unit. For example, 1 second or 5 mins. The default value of 0 sec means that the Processor should run as often as possible as long as it has data to process. This is true for any time duration of 0, regardless of the time unit (i.e., 0 sec, 0 mins, 0 days). For an explanation of values that are applicable for the CRON driven Scheduling Strategy, see the description of the CRON driven Scheduling Strategy itself.

The right-hand side of the tab contains a slider for choosing the `Run duration`. This controls how long the Processor should be scheduled to run each time that it is triggered. On the left-hand side of the slider, it is marked `Lower latency` while the right-hand side is marked `Higher throughput`. When a Processor finishes running, it must update the repository in order to transfer the FlowFiles to the next Connection. Updating the repository is expensive, so the more work that can be done at once before updating the repository, the more work the Processor can handle (Higher throughput). However, this means that the next Processor cannot start processing those FlowFiles until the previous Process updates this repository. As a result, the latency will be longer (the time required to process the FlowFile from beginning to end will be longer). As a result, the slider provides a spectrum from which the DFM can choose to favor Lower Latency or Higher Throughput.

#### Properties Tab
The Properties Tab provides a mechanism to configure Processor-specific behavior. There are no default properties. Each type of Processor must define which Properties make sense for its use case. Below, we see the Properties Tab for a RouteOnAttribute Processor:

![processor properties tab](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/processor-properties-tab.png)

This Processor, by default, has only a single property: `Routing Strategy`. The default value is `Route on Property name`. Next to the name of this property is a small question-mark symbol ( `Question Mark` ). This help symbol is seen in other places throughout the User Interface, and it indicates that more information is available. Hovering over this symbol with the mouse will provide additional details about the property and the default value, as well as historical values that have been set for the Property.

Clicking on the property value will allow you to change the value. Depending on the values that are allowed for the property, the user is either provided a drop-down from which to choose a value or is given a text area to type a value:

![processor property](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/processor-property.png)

In the top-right corner of the tab is a button for adding a New Property. Clicking this button will provide with a dialog to enter the name and value of a new property. Not all Processors allow User-Defined properties. In processors that do not allow them, the Processor becomes invalid when User-Defined properties are applied. RouteOnAttribute, however, does allow User-Defined properties. In fact, this Processor will not be valid until the user has added a property.

![processor dynamic property](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/processor-dynamic-property.png)

Note that after a User-Defined property has been added, an icon will appear on the right-hand side of that row ( `Delete Icon` ). Clicking this button will remove the User-Defined property from the Processor.

Some processors also have an Advanced User Interface (UI) built into them. For example, the UpdateAttribute processor has an Advanced UI. To access the Advanced UI, click the `Advanced` button that appears at the bottom of the Configure Processor window. Only processors that have an Advanced UI will have this button.

#### Comments Tab
The last tab in the Processor configuration dialog is the Comments tab. This tab simply provides an area for users to include whatever comments are appropriate for this component. Use of the Comments tab is optional:

![processor comments tab](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/processor-comments-tab.png)

<br/>
Back to <a href="#top">Top</a> | <a href="#processors">Section Top</a>

## Controller Services
Controller Service are shared services that can be used by Processors, Reporting Tasks, and the other Controller Services to utilize for configuration or task execution. Normally they provide access to a shared resource, such as a database or ssl context, or externally managed count. In a simplified view, Controller Service is a package of configuration parameters and code that does soemthing in the background. Some examples are :
1. Connections to external services, for instance databases and APIs, where the controller service encapsulates the connection parameters
1. Record Readers/Writers that tell record processors how to interpret data formats
1. Reporting Tasks that send statistics about ThreadConnect on a regular basis, for example to a monitoring service
1. Sharing state between processors and cluster nodes, for instance with cache services.

Thread Connect has many different types of Controller Services including extensions to existing standard Controller Services. Extensions are custom Controller Services created by developers of Thread Connect. Following is the list of existing custom Controller Services
1. SAPConnection
2. OracleConnection

### Adding Controller Services for Reporting Tasks
Within the Controller (the infrastructure that executes the dataflow), Controller Service availability is limited to Reporting Tasks and other services defined here. This scoping works in hand with the scoping implemented within the dataflow context. Users with permissions to Reporting Tasks will also have access to services defined here.

To add a Controller Service for a reporting task, select Controller Settings from the Global Menu.
![global menu controller settings](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/global-menu-controller-settings.png)

This displays the ThreadConnect Settings window. The window has four tabs: General, Reporting Task Controller Services, Reporting Tasks and Registry Clients. The General tab provides settings for the overall maximum thread counts of the instance.
![controller settings general tab](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/controller-settings-general-tab.png)

To the right of the General tab is the Reporting Task Controller Services tab. From this tab, the user may click the "+" button in the upper-right corner to create a new Controller Service.
![controller settings reporting task tab](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/controller-settings-reporting-task-tab.png)

The Add Controller Service window opens. This window is similar to the Add Processor window. It provides a list of the available Controller Services on the right and a tag cloud, showing the most common category tags used for Controller Services, on the left. The user may click any tag in the tag cloud in order to narrow down the list of Controller Services to those that fit the categories desired. The user may also use the Filter field at the top-right of the window to search for the desired Controller Service or use the Source drop-down at the top-left to filter the list by the group who created them. Upon selecting a Controller Service from the list, the user can see a description of the service below. Select the desired controller service and click Add, or simply double-click the name of the service to add it.
![add controller service](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/controller-settings-add-cs-dialog.png)

Once you have added a Controller Service, you can configure it by clicking the Configure button in the far-right column. Other buttons in this column include Enable, Remove and Access Policies.

![controller service settings](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/controller-service-settings.png)

You can obtain information about Controller Services by clicking the Usage and Alerts buttons in the left-hand column.
![controller service status](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/controller-service-status.png)

When the user clicks the Configure button, a Configure Controller Service window opens. It has three tabs: Settings, Properties,and Comments. This window is similar to the Configure Processor window. The Settings tab provides a place for the user to give the Controller Service a unique name (if desired). It also lists the UUID, Type, Bundle and Support information for the service and provides a list of other components (reporting tasks or other controller services) that reference the service.
![controller service settings tab](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/controller-service-settings-tab.png)

The Properties tab lists the various properties that apply to the particular controller service. As with configuring processors, the user may hover over the question mark icons to see more information about each property.
![property help icon](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/property-help-icon.png)

The Comments tab is just an open-text field, where the user may include comments about the service. After configuring a Controller Service, click the Apply button to apply the configuration and close the window, or click the Cancel button to cancel the changes and close the window.

### Adding Controller Services for Dataflows
Within the dataflow, to scope a Controller Service and limit it's availability, a Controller Service can be created within any Process Group. Controller Services created within a Process Group will be available to all descendent components. This means that the service will be available to all Processors and Controller Services defined in that Process Group and below. In a typical multi-tenant environment users permissions will typically be bound to a Process Group. By scoping the Controller Service in the same manner, it's usage is limited accordingly.

To add a Controller Service for a dataflow, you can either right click a Process Group and select Configure, or click Configure from the Operate Palette.
![process group configure menu](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/process-group-configure-menu.png)

When you click Configure from the Operate Palette with nothing selected on your canvas, you add a Controller Service for your Root Process Group. That Controller Service is then available to all nested Process Groups in your dataflow. When you select a Process Group on the canvas and then click Configure from either the Operate Palette or the Process Group context menu, the service will be available to all Processors and Controller Services defined in that Process Group and below

![process group controller services tab](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/process-group-controller-services-tab.png)

Use the following steps to add a Controller Service:

1. Click Configure, either from the Operate Palette, or from the Process Group context menu. This displays the process group Configuration window. The window has two tabs: General and Controller Services. The General tab is for settings that pertain to general information about the process group. For example, if configuring the root process group, the user can provide a unique name for the overall dataflow, as well as comments that describe the flow (Note: this information is visible to any other ThreadConnect instance that connects remotely to this instance (using Remote Process Groups, a.k.a., Site-to-Site)).
![process group general tab](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/process-group-general-tab.png)

1. From the Process Group Configuration page, select the Controller Services tab.

1. Click the "+" button to display the Add Controller Service dialog.

1. Select the Controller Service desired, and click Add.

1. Perform any necessary Controller Service configuration tasks by clicking the Configure icon () in the right-hand column.

### Enabling/Disabling Controller Services
After a Controller Service has been configured, it must be enabled in order to run. Do this using the Enable button ![enable component icon](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/enable-component-icon.png) in the far-right column of the Controller Services tab. In order to modify an existing/running controller service, the user needs to stop/disable it (as well as all referencing reporting tasks and controller services). Do this using the Disable button ![disable component icon](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/disable-component-icon.png). Rather than having to hunt down each component that is referenced by that controller service, the user has the ability to stop/disable them when disabling the controller service in question. When enabling a controller service, the user has the option to either start/enable the controller service and all referencing components or start/enable only the controller service itself.
![controller service scope type](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/controller-service-scope-type.png)

### ​Reporting Tasks
Reporting Tasks run in the background to provide statistical reports about what is happening in the ThreadConnect instance. The user adds and configures Reporting Tasks similar to the process for Controller Services. To add a Reporting Task, select Controller Settings from the Global Menu.
![global menu controller settings](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/global-menu-controller-settings.png)

This displays the ThreadConnect Settings window. Select the Reporting Tasks tab and click the "+" button in the upper-right corner to create a new Reporting Task.
![controller settings reporting tab](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/controller-settings-reporting-tab.png)

The Add Reporting Task window opens. This window is similar to the Add Processor window. It provides a list of the available Reporting Tasks on the right and a tag cloud, showing the most common category tags used for Reporting Tasks, on the left. The user may click any tag in the tag cloud in order to narrow down the list of Reporting Tasks to those that fit the categories desired. The user may also use the Filter field at the top-right of the window to search for the desired Reporting Task or use the Source drop-down at the top-left to filter the list by the group who created them. Upon selecting a Reporting Task from the list, the user can see a description of the task below. Select the desired reporting task and click Add, or simply double-click the name of the service to add it.

![reporting task list](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/reporting-task-list.png)

Once a Reporting Task has been added, the user may configure it by clicking the Edit button in the far-right column. Other buttons in this column include Start, Remove, State and Access Policies.

![reporting task settings](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/reporting-task-settings.png)

You can obtain information about Reporting Tasks by clicking the View Details, Usage, and Alerts buttons in the left-hand column.
![reporting task status](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/reporting-task-status.png)

When the user clicks the Edit button, a Configure Reporting Task window opens. It has three tabs: Settings, Properties, and Comments. This window is similar to the Configure Processor window. The Settings tab provides a place for the user to give the Reporting Task a unique name (if desired). It also lists the UUID, Type, and Bundle information for the task and provides settings for the task's Scheduling Strategy and Run Schedule (similar to the same settings in a processor). The user may hover the mouse over the question mark icons to see more information about each setting.

![reporting task settings tab](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/reporting-task-settings-tab.png)

The Properties tab lists the various properties that may be configured for the task. The user may hover the mouse over the question mark icons to see more information about each property.
![reporting task properties tab](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/reporting-task-properties-tab.png)

The Comments tab is just an open-text field, where the user may include comments about the task. After configuring the Reporting Task, click the Apply button to apply the configuration and close the window, or click the Cancel button to cancel the changes and close the window.

When you want to run the Reporting Task, click the Start button ![reporting task start icon](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/reporting-task-start-icon.png).

<br/>
Back to <a href="#top">Top</a> | <a href="#controller-services">Section Top</a>

## File Resources
One of the most powerful features of ThreadConnect is uploading user Files from their local file system to the instance of ThreadConnect. This provides a very simple mechanism for using user Files into Processors/Controller Services. Uploaded Files provide flexibility for users to easily upload Files and avoid the pain of manually placing them.

To upload a File, click the "Upload File" ![upload file icon](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/upload-file-icon.png) button in the Operate Palette ( sits to the left-hand side of the screen). This will display the Upload File dialog. 

![upload file dialog](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/upload-file-dialog.png)

Click the find icon and use the File Selection dialog to choose which File to upload. Select the file and click Open. Clicking the "Upload" button will attempt to upload the File. File will be uploaded if it belongs to one of the allowed extension types and File should be within threshold size limit

Normally, File of type **JSON**, **TXT**, **XML**, **XSD** and **XSLT** are allowed. File Size is restricted to **10 MB** max. Attempting to upload File beyond file size or unsupported extension will result in error.

![unsupported extension dialog](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/unsupported-extension-dialog.png)

Once the File has been successfully uploaded, you can select Files from the Global Menu to open a dialog that displays all of the Files that are currently available to reference into Processors and Controller Services, filter the Files to see only those of interest and delete Files if needed.

![global menu file uploads](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/global-menu-file-uploads.png)

![file upload lists](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/file-upload-lists.png)

![file upload access policies](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/file-upload-access-policies.png)

### Assing Policies to a File
User can give access to Files based on who can access and level of their access such as view, delete or assigning policies to others. Click on policies icon ![policy icon](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/policy-icon.png) to assign policies which is same as [Component Policy](#component-level-policies) 

```
NOTE: By default, User himself won't have access to the uploaded file. However, he can add himself from policies button which is accessible.
```

### Referencing User File into Processors and Controller Services
Uploaded Files can be picked up from uploaded directory by providing a Function in Expression Language which returns path to the stored file. The Function takes zero or one argument, the argument represents the name of the File you would want to reference. An empty argument will result in all Files being fetch from the uploaded directory. Not all Processor/Controller Service properties support the Expression Language, however. 

To reference a file abc.txt into Processors, wrtie $UserFileDirectory('abc.txt').

![referencing user files](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/referencing-user-files.png)

<br/>
Back to <a href="#top">Top</a> | <a href="#file-resources">Section Top</a>

## Starting and Stopping Data Flows
TC is used to build seamless data integrations between systems. Dataflow in TC is referred as an automated and managed flow of information between systems. TC provides web-based user interface for design, control, feedback, and monitoring of dataflows.

It is highly configurable along several dimensions of quality of service, such as loss-tolerant versus guaranteed delivery, low latency versus high throughput, and priority-based queuing. TC provides fine-grained data provenance for all data received,

forked, joined cloned, modified, sent, and ultimately dropped upon reaching its configured end-state. User (Dataflow Manager) can create automated dataflow by dragging components from the Components part of the toolbar to the canvas and then connecting the components 

together via Connections. Processor is the basic component of any dataflow in TC as it is responsible for data ingress, egress, routing, and manipulating. Process Groups can be used to logically group a set of components so that the dataflow is easier to understand and maintain.

### Example Dataflow
Steps to create a simple Dataflow consisting of two processors: GenerateFlowFile and LogAttribute.

Drag the GenerateFlowFile and LogAttribute processors to the canvas and connect them, configure them as follows:

Generate FlowFile
On the Scheduling tab, set Run schedule to: 5 sec. Note that the GenerateFlowFile processor can create many FlowFiles very quickly; that’s why setting the Run schedule is important so that this flow does not overwhelm the system TC is running on.

On the Properties tab, set File Size to: 10 kb

Log Attribute
On the Settings tab, under Auto-terminate relationships, select the checkbox next to Success. This will terminate FlowFiles after this processor has successfully processed them.

Also on the Settings tab, set the Bulletin level to Info. This way, when the dataflow is running, this processor will display the bulletin icon, and the user may hover over it with the mouse to see the attributes that the processor is logging.

The dataflow should look like the following:

![Dataflow Example](https://github.com/Thread-Connect/tc-wiki/blob/master/docs/img/tc-example-dataflow.PNG)

### Starting a Component of Dataflow
When a component is added to the canvas, it is in the Stopped state. In order to cause the component to be triggered, the component must be started. 

In order to start a component, the following conditions must be met:
-The component’s configuration must be valid.
-All defined Relationships for the component must be connected to another component or auto-terminated.
-The component must be stopped.
-The component must be enabled.
-The component must have no active tasks. 

Components can be started by selecting all of the components to start and then clicking the Start button in the Operate Palette or by right-clicking a single component and choosing Start from the context menu.

If starting a Process Group, all components within that Process Group (including child Process Groups) will be started, with the exception of those components that are invalid or disabled.

Once started, the status indicator of a Processor will change to a Play symbol.

![Starting DataFlow](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/starting-component.png)

### Stopping a Component of Dataflow
A component can be stopped any time that it is running. A component is stopped by right-clicking on the component and clicking Stop from the context menu, or by selecting the component and clicking the Stop button in the Operate Palette.

If a Process Group is stopped, all of the components within the Process Group (including child Process Groups) will be stopped.

Once stopped, the status indicator of a component will change to the Stop symbol.

Stopping a component does not interrupt its currently running tasks. Rather, it stops scheduling new tasks to be performed. The number of active tasks is shown in the top-right corner of the Processor.

![Stopping DataFlow](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/stopping-component.png)

### Enabling/Disabling a Component
When a component is enabled, it is able to be started. Users may choose to disable components when they are part of a dataflow that is still being assembled, for example. Typically, if a component is not intended to be run, the component is disabled, rather than being left in the Stopped state. 

This helps to distinguish between components that are intentionally not running and those that may have been stopped temporarily (for instance, to change the component’s configuration) and inadvertently were never restarted.

When it is desirable to re-enable a component, it can be enabled by selecting the component and clicking the Enable button in the Operate Palette. This is available only when the selected component or components are disabled. Alternatively, a component can be enabled by checking the checkbox next to

the "Enabled" option in the Settings tab of the Processor configuration dialog or the configuration dialog for a Port. Once enabled, the component’s status indicator will change to either Invalid or Stopped, depending on whether or not the component is valid.

A component is then disabled by selecting the component and clicking the Disable button in the Operate Palette, or by clearing the checkbox next to the "Enabled" option in the Settings tab of the Processor configuration dialog or the configuration dialog for a Port.

Only Ports and Processors can be enabled and disabled.

![Enable Component](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/enable-component.png)

![Disable Component](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/disable-component.png)

### Monitoring of Dataflow
TC provides a great deal of information about the DataFlow in order to monitor its health and status. The Status bar provides information about the overall system health. Processors, Process Groups, and Remote Process Groups provide fine-grained details about their operations. 

Connections and Process Groups provide information about the amount of data in their queues. The Summary Page provides information about all of the components on the canvas in a tabular format and also provides System Diagnostics that include disk usage, CPU utilization, and Java Heap and Garbage Collection information. 

In a clustered environment, this information is available per-node or as aggregates across the entire cluster.  

![TC Summary](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc-summary-dialog.PNG)

<br/>
Back to <a href="#top">Top</a> | <a href="#starting-and-stopping-data-flows">Section Top</a>

## Exposing a Web API
Thread Connect offers the ability to expose a Web API endpoint directly from the canvas by using the HandleHTTPRequest processor. There are many use cases where this is desired and it is only a matter of dragging the processor onto the canvas and then configuring it based on the table below. A standard scheme is in place that must be followed for the endpoint to be made available. See the table below for details:

Context Path | HandleHttpRequest Port
-------------|-----------------------
/api/1/ | 8101
/api/2/ | 8102
/api/3/ | 8103
/api/4/ | 8104
/api/5/ | 8105
/api/6/ | 8106
/api/7/ | 8107
/api/8/ | 8108
/api/9/ | 8109
/api/10/ | 8110


To use the above API routing scheme, configure the HandleHttpRequest processor to one of the ports listed above (in the Configure menu -> Properties tab -> Port property). When the processor is started, a web endpoint will be available via the corresponding Context Path and UI URL. 

Example:

HandleHttpRequest processor is configured for GET requests on port 8101. The application instance URL is `https://abc-123-thread-connect.some.cloud.com`. The web api endpoint is able to be accessed by making a GET request to the following: `https://abc-123-thread-connect.some.cloud.com/api/1/`. The web api endpoint would also be accessible with the following: `https://abc-123-thread-connect.some.cloud.com/api/1/some/additional/path/` since the base path is present (`/api/1/`).

<br/>
Back to <a href="#top">Top</a> | <a href="#exposing-a-web-api">Section Top</a>

## Connecting to External Systems
_No content at this time._

## Enterprise Connect
One of the main usecases for Thread Connect is to be able to connect to external systems and be able to send & recieve data. Enterprise Connect(EC) establishes a secure channel between the endpoints to facilitate data transfer or data access between Source and Destination applications. ThreadConnect provides a seamless way to configure EC as a controller service, which can be used as a tool to connect any two endpoints. The potential end points behaving as client and server could be anything between two private cloud systems, a public and a private cloud system or even an on-prem system and a cloud system. 

### Configure Enterprise Connect controller service

EC controller service supports two modes namely Client and Server. Based on the requirement, controller service can be setup in either client or server mode. To Configure EC controller service, click the Global menu on the top right corner of the  UI canvas (as highlighted in the image). 

![EC Global menu](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc-global-menu-ec-access.PNG)

Click "Controller Settings" in the drop-down menu which brings up separate dialog window. Switch to "Enterprise Connect" Tab of the Controller Settings window.

![EC Setting tab](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc-settings-tab-ec.png)

To create a new EC controller service, clink on ![EC Add symbol](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc-ec-add-symbol.png) button, to open the configuration window. The Configuration dialog contains required set of properties for setting up EC controller service as either client or server mode (based on the VCAP output, generated at the time of Enterprise Service creation).
 
![EC Agent Dailog](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc-ec-agent-config-tab.png)

Based on the mode, additional fields must be provided on clicking "NEXT" button (Additional Properties for Client & Server mode respectively as shown in the images) 

![EC Client mode](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc-ec-client-mode.png)

![EC Server mode](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc-ec-server-mode.png)

After filling out the required fields, click on "ADD" button. Once the EC controller service has been added, it can enabled by clicking ![EC Enable](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc-ec-cs-enable.png) button and disabled using ![EC Disable](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc-ec-cs-disable.png) button. The Enterprise Connect tab lists all the EC controller services that has been created. 

![EC CS Lists](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc-ec-cs-lists.png)

To edit an existing EC controller service entry, click on ![EC Settings Button](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc-ec-settings-button.png) settings button which opens a dialog window. Click on the "PROPERTIES" tab to view and edit the properties. Click "APPLY" button to save the changes. The properties are editable only when they disabled.

After creating the controller service, the port value provided in the client/server mode must be used as the port to refer to the Destination/Source application respectively by any connectors or controller services of ThreadConnect which requires TCP connection. Providing wrong port causes the controller service to throw exceptions.

``` 
NOTE: As a Prerequisite, the EC controller service requires EC Predix Service - EC Gateway to be setup and ready to use.
```

### How to use Enterprise Connect controller service in a Flow

To connect to a Database application, assuming EC Server & EC Gateway being setup and running.  EC controller service of ThreadConnect can be set up as Client to create a connection to the Server. In order to query the Database application from ThreadConnect, the DBCP controller service can be setup with the Listening port provided in the EC controller service (Client) configuration as shown below. This allows to create a direct connection from the client to server for data flow. Thereby reducing the need for setting up proxies and opening firewall.

![EC Sample ](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc-ec-sample.png)

## Thread Connect Custom Extensions
_No content at this time._

## Setting Up Registry
When you subscribe for a new Thread Connect service instance, you are also provided with a TC-Registry instance inbuilt with it. This instance is basically an extended Nifi-Registry instance with some additional features. 
Once you successfully create a TC service instance and create a service key to obtain the service instance info, you can access the Registry UI for the service by copying the TC-REGISTRY-UI link from the VCAP output. Paste the URL into the browser bar and you should be directed to the TC-Registry login screen. An example TC-Registry URL is ` https://activate-thread-connect.run.pcs.aws-usw02-dev.ice.predix.io/v1beta/registry/d03922cd-a7ce-4450-8330-aa1ccf2ee495`

The first time you open Registry, it is empty as nothing has been created yet. You can save your data flows that you create in TC and categorize them into buckets. Buckets have to be created from the TC-Registry UI whereas you can save or version control a process group from TC-UI which we'll see later.

![image](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc_registry_registry_empty.png)

To create a new bucket or check existing ones, you can click on the wrench icon on top right corner in TC-Registry UI.

![image](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc_registry_create_new_bucket.png)

Click on new bucket button, this opens a pop up window where you can fill in name of the bucket that you want to create. Once done, click on `CREATE`. 

![image](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc_registry_add_new_bucket.png)

Once the bucket is created it will be listed in you buckets list.

![image](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc_registry_new_bucket_list.png)

To be able to version control your data flows in TC, you need to set up your registry URL in controller settings. To do this, click on the controller settings option from the menu in top right corner of TC-UI.

![image](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc_registry_controller_settings.png)

In the controller settings window that pops up, go to the registry clients tab. Here, all the TC registry instances will be listed. To link your TC-Registry instance provided while subscribing to TC, click on on the plus sign in the top right corner. 

![image](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc_registry_controller_settings_menu.png)

In the Add Registry Client page, enter the name, URL and description of your TC-Registry instance and click on 'ADD'. 

![image](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc_registry_add_registry_client.png)

You can now see your TC-Registry URL listed in the Registry Clients tab in controller settings menu.

![image](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc_registry_new_bucket_list.png)

<br/>
Back to <a href="#top">Top</a> | <a href="#setting-up-registry">Section Top</a>

### Versioning Data Flows

Once you have added you TC-Registry URL as registry client, you can now version your data flows, save them into buckets, manage versions, restore versions and do much more.

- To add flow to a bucket for first time:

 To version a flow, make sure it is in process group. Right click the process group and select `version` and then `Start version control` from menu.

![image](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc_registry_start_version_control.png)

 You'll see a new window open. In this `Save Flow Version` window you can select the bucket to use, name your flow and provide additional details. Click on `SAVE`.

![image](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc_registry_add_version_control.png)

 You'll get a green tick on the process group once your flow is versioned.

![image](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc_registry_version_controlled_pg.png)

- To import a flow from bucket

To import an already version controlled data flow from registry, drag a new process group icon from the toolbar. In the window that pops up, select import option. Select you bucket, flow name and the correct version and click `IMPORT`. You'll see your flow imported on the canvas.

![image](https://github.com/thread-connect/tc-wiki/blob/master/docs/img/tc_registry_import_flow.png)

- To commit a new version for a flow:

To commit a new version for an already versioned flow, again right click the process group that has changes. Select `version` and then `Commit local changes`. In the new window, add you message and click `SAVE. A new version for the flow will be created and saved. 

- To revert to a earlier version of a flow:

To revert the flow to am earlier version, right click the process group. Select `Version` and then `Revert version control`. In the new window, select the version you want to revert to and click `SAVE`.
 
- To stop version control for a data flow:

To stop version control for you process group, right click the process group. Select `Version` and then `Stop version control.` 

<br/>
Back to <a href="#top">Top</a> | <a href="#versioning-data-flows">Section Top</a>

## Trying Out Examples
The Thread Connect Team has compiled a list of common use cases and created example templates to help users get started in understanding the power of TC. The list will continue to grow and is by no means exhaustive. To try out one of the example templates, do the following:
1. Clone or download this repo
2. Upload the template xml file to the TC canvas by using the template upload button
3. Drag the top level Template toolbar item onto the canvas
4. Select the uploaded template
5. Start the data flow

While the TC Team has made every effort to make this as easy as possible, there may be cases where some modification will need to be made for the data flow to run. This will be a good opportunity to trace the data flow and understand its use case. Specific details on each of the examples are in the readme of the examples directory of this repo. 

<br/>
<a href="#top">Back to Top</a>
<hr/><br/>

# Common Issues
_No content at this time._

## Troubleshooting
_No content at this time._

## Frequently Asked Questions
_No content at this time._

<br/>
<a href="#top">Back to Top</a>
<hr/><br/>

# Release Notes

## Q3 2018
<details><summary>Version rel-1.2.10</summary>

TC-Mapper Version 1.0.0

ThreadConnnectMapper processor enables users to create data transformations between source and target schema elements visually. Internally these transformations are used to transform incoming Source data to its corresponding Target format. 

Mapper Release Features 
* Supports XML to XML and JSON to JSON transformations.
* Import Source and Target schema files (either .xml or .json) based on its type (XML/JSON).
* Option to edit the loaded schema files.
* XML/JSON syntax validation of the loaded schema files (Error highlight).
* Display the loaded schema files of Source and Target as Mappable tree. 
* Supports 1:1 visual mapping from Source to Target.
* User can delete all the mappings on clicking Reset and individual mapping on double click.
* Generates XSLT and JOLT SPEC based on the visual mapping.
* Generated transformation transforms incoming XML/JSON data internally.


SAP Connector Version 1.0.0

SAP connectors are used to communicate with SAP systems using IDOCs and BAPIs.

BAPI processor supports:		
* Connection to SAP system using SAP Connector library
* Discovery of BAPIs using wildcard character search.
* Import of Metadata, request and response profile, for selected BAPI.
* Ability to download the BAPI metadata.
* Execution of BAPIs in SAP system.
* Reprocessing of flow files when there is a connection timeout.
* Output format of BAPI response as XML or JSON.

IDOC processor supports:
* Receive IDOCs from SAP system configured in the SAP processor.
* Add IDOC control headers to the ThreadConnect Attributes
* Output IDOC received from SAP in XML or JSON format.
* IDOC Packaging- receive packaged IDOCs from SAP system and process them as separate flow-files in Thread Connect.
* Post IDOCs to SAP system configured in the processor
* Ability to update control headers using dynamic processor property, and ThreadConnect Attributes in case of Post IDOC.
* Reprocessing of flow files when there is a connection timeout for Post IDOC.
* Error Handling for general exceptions related to ThreadConnect Attributes.
* IDOC Packaging receive packaged IDOCs from the upstream process flow in Thread connect and process the IDOCs in packages to SAP system.

Salesforce Connector Version 1.0.0

Salesforce GET Operation Connector is used to perform Query action against a specific Salesforce record type or object (Account, Opportunity, Contact, etc). The Connector returns zero-to-many object record documents from a single Query request based on zero or more filters applied to the SOQL Query.

Connector Release Features 
* Connection to any native Salesforce application, including Sales Cloud and Service Cloud or Force.com
* Direct insert of SOQL query with one or more filters.
* Identify and fetch soft-deleted records from Salesforce.
* Support for batching object records fetched from Salesforce. Batching size is limited from 200 to 2000 object records.
* Limit on maximum number of object records to return from Salesforce. 
* Bulk API enablement to efficiently query large data sets and reduce the number of API requests. A bulk query can retrieve up to 15GB of data. This enablement mode can be use when more than 10,000 records are to be fetched.
* PK (primary key) Chunking support which can split bulk queries into chunks. Each chunk is processed as a separate batch with chunkSize configurable from a connector or automatically done by connector. 


Oracle Connector Version 1.0.0

Oracle Adapters are used to perform operations on different integration interface types by connecting to Oracle DB, Oracle AQ Streams and Oracle E-Business Suite through JDBC. Integration interface types include executing action call stored procedures and functions, enqueuing and dequeuing messages from the AQ stream.
AQ Features
* Connection to Oracle AQ Streams with the help of JDBC.
* Enqueue and Dequeue of AQ messages with ADT payload to or from the AQ queue.
* Retrieval of metadata information of AQ queue .
* Support for registering new subscribers to the event. 
* AQ messages can now be sent to intended recipients during enqueue operation.
* Polling mechanism which polls the AQ queue for messages.
* Dequeue conditions which can help consumers to dequeue messages faster.
* Message priorities and identifiers can be set which can help dequeuing agent to dequeue messages faster.
* Threshold limit can be set for while dequeuing payloads beyond which messages are not dequeued. 

E-Business Suite features
* Connection to Oracle DB and Oracle E-Business Suite with the help of JDBC.
* Execution of action call Oracle PLSQL Stored Procedures and Functions as defined in Oracle Integration Repository PLSQL interfaces.
* Capability to handle request in XML/JSON format for executing action call stored procedures and functions.
* Reprocessing of failed execution with configurable retry count.
* Provides functionality to search and select procedures and also help retrieving metadata information of procedures. The term procedure used here is to mean both stored procedures and functions.
* Supports wide range of Oracle data types.

Oracle8i Connector Version 1.0.0

Oracle8i Connection Service is a modification to Apache DBCP Connection Pool for connection to Oracle 8i databases.
Oracle8i Release Features		
* Connection to Oracle8i databases with fix connection pool size 
* Isolates Oracle8i driver and doesn't register it at system classloader level 
* Upgrade from TC 1.1 to support on TC 1.5

EC-TC Integration (Connecting to the data sources from another network (on-premise) )
 
* EC Agent executable is readily available for Thread Connect.
* EC Controller Service is accessible from main menu Main Menu > Controller Settings > Enterprise Connect.
* EC Agent can be easily configured in Client and server modes, will be enabled or disabled.
* Multiple EC Clients and Multiple EC Servers can be configured.
* All configured EC Agents can be seen on the EC controller service.
* Examples connectors that can be used with EC are – Postgres, Oracle, RabbitMQ, Sftp, SSH etc – Anything that requires a native TCP connection
 
Prerequisite: Enterprise Connect Predix Service - EC Gateway are setup and ready to use.

</details>

<br/>
<br/>
<a href="#top">Back to Top</a>
<hr/><br/>