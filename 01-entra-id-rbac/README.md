# azure-admin-labs
## Lab 1: Microsoft Entra ID and RBAC
## Goal
My goal was to better understand Entra ID and RBAC.

## Steps and Evidence
### 1. Roles assigned
The Lab-Readers group got the Reader role on rg-rbac-lab, so lab-reader has read-only access. 
Lab-Contributors group got the Contributor role, which means the user or users can create and manage resources in rg-rbac-lab.

![Role assignments](04-role-assignments.jpeg[1].jpg)

### 2. Reader is denied
When I signed in as lab-reader I attempted to deploy an Azure resource, namely a storage account and an error message showed that lab-reader does not have authorisation to create or manage resource in rg-rbac-lab.

![Reader denied](01-lab-reader-denied_action.jpeg[1].jpg)

### 3. Contributor succeeds
I signed in as lab-contributor and I was successful in creating a storage account, its name was rls01.

![Storage account created](02-contributor-created.jpeg[1].jpeg) 

### 4. Activity log
The activity log records changes made to Azure resources, including who made them, when and whether they succeeded. Here it shows that lab-contributor successfully updated the file service settings on storage account rls01.

![Activity log](03-activity-_log.jpeg[1].jpg) 

### What I learned
I learned to locate roles that are intended to be assigned to specific users, as roles differ with regards to availability. I now understand how to enroll a new user and to create a group that users will occupy and assign it a role.

## Problems I fixed
I was able to assign Reader role to Lab-Readers group, but I could not locate and assign Contributor role to Lab-Contributors group. I searched for the role in the wrong location which was Job function roles and not in the Privileged administrator roles. It was then possible to assign the intended role to its intended group.
