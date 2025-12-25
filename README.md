# Linux File & Permission Managment Project 

## Environment
- OS: Ubuntu (Dual Boot)
- Documentation: GitHub (Markdown)
- Project Type: Hands-on Linux Administration

## Objective
To  Design and implement a secure, group-based Linux file permission model simulating a real-world enterprice environment.

## Project Status 
Completed - Fully implemented, tested, and documented.

## Project Directory Structure
![Project directory structure](screenshots/01-project-structure.png)

## Step 1: Understanding Linux users

### Commands Used
- Whoami
- id

### Explanation
Linux is a multy-user operating system. Every user has a unique UID and belongs to one opr more groups. Permissions are enforced baed on user and group identity.

### Current User Identity
![Current user identity](screenshots/02-user-identity.png)

## Step 2: Creating Department Groups

### groups Created 
-hr
-finance
-engineering

### Commands Used 
sudo groupadd hr
sudo groupadd finance
sudo groupadd engineering

### Explanation
Groups were created to represent company departments. In Linux, permission are commonly managed at the group level to control access efficiently.

### Department Groups Created
![Department groups created](screenshots/03-group-creation.png)

## Step 3: Creating Users
- roy (hr)
- dutta (finance)
- khan (engineering)

### commands Used
sudo useradd -m username
sudo passwd username

### Explanatin
Each user represent an employee account within the organization.

### User Created
![User created](screenshots/04-user-creation.png)

### User Verification
![User verification](screenshots/05-user-verification.png)

### What I learned 
- How to create users
- How Linux stores users account information

## Step 4: Assigning Users to Groups 

### Commands Used 
sudo usermod -aG group user

### Explanation
Users were assigned to department groups to enable group-based permission management.

## Step 5: Creating Company Directories
/company/hr
/company/finance
/company/engineering
/company/shared

### Commands Used
sudo mkdir /company/hr
sudo mkdir /company/finance
sudo mkdir /company/engineering
sudo mkdir /company/shared

### Explanation
A centralized company directory structure was created to simulate departmental data separation in an enterprice enviroment

### Company Directory Structure
![Company directory structure](screenshots/06-company-directories.png)

## Step 6: Assigning Group Ownership

### Commands Used
sudo chown :hr /company/hr
sudo chown :finance /company/finance
sudo chown :engineering /company/engineering
sudo chown :engineering /company/shared

### Explanation
Group Ownership was updated so that each department directory is associated with its respective department group. the owner was intentionally kapt as root to maintain system-level
control,while groups were given access for daily operations.

### Group Ownership Assigned
![Group ownership assigned](screenshots/07-group-ownership-assigned.png)

### Group Ownership Verification
![Group ownership verification](screenshots/08-group-ownership-verification.png)

## Step 7: Enforcing Permission

### Commands Used
sudo chmod 770 /company/hr
sudo chmod 770 /company/finance
sudo chmod 770 /company/engineering
sudo chmod 777 /company/shared

### Explanation 
Permissions were configured using numeric mode to restrict access to sensitive directories. Department directories were limited to their respective groups, while shared directory
was made accessible to all users collaboration.

### What I Learned 
- How chmod control read, write, and execute permissions
- How numeric permission modes enforce security boundaries

### Permission Enforcement
![Permission enforcement](screenshots/09-permission-enforcement.png)

## Step 8: Permission Testing as HR User

### Actions Performed 
- Accessed HR directory successfully
- Blocked from Finance and Engineering directories
- Accessed shared directory successfully

### Result 
Permission behaved as expected, enforcing department-level isolation.

### Permission Testing 1
![Permission Testing 1](screenshots/10-hr-permission-testing.png)

## Step 9: Permission Testing as Finance User

### Result
Finance user was restricted to finance resources and allowed shared access.

### Permission Testing 2
![Permission testing 2](screenshots/11-finance-permission-testing.png)

## Step 10: Permission Testing as Engineering User

### Result
Engineering user access aligned with defined permission rules.

### Permission Testing 3
![Permission testing 3](screenshots/12-engineering-permission-testing.png)

## Step 11: Hardening Shared Directory Access

### Issue Identified
The shared directory initially used 777 permission, which is insecure in production environments.

### Solution Implemented A dedicated shared group was created and assigned ownership of the shared directory. Access was restricted using group-based permission.

### Commands Used 
sudo groupadd shared
sudo usermod -aG shared username
sudo chown :shared /company/shared
sudo chmod 777 /company/shared

### Result 
Shared access is now limited to authorized users while preventing unrestricted system-wide access.

### Shared Directory Hardening 1
![Shared directory hardening 1](https://raw.githubusercontent.com/deepdutta01/file-permission-management/main/screenshots/13-shared-group-creation.png)

### Shared Directory Hardening 2
![Shared directory hardening 2](screenshots/14-shared-group-membership.png)

### Shared Directory Hardening 3
![Shared Directory Hardening 3](screenshots/15-shared-directory-access-test.png) 

## What I Learned 
- Linux user and group management fundamentals
- How ownership and permissions interact in Linux
- Numeric permission modes (chmod) and their security implications
- How group-based access control enforces leaste privilege
- How to validate permission using real user testing

## Security Relevance
This project demonstrates core Linux access control concepts used in SOC and system administration roles, including privilege enforcement, role-based access,
and permission auditing.























