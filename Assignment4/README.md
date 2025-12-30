SYSTEM MANAGER ANSIBLE ROLE – ASSIGNMENT REPORT
==============================================

This assignment demonstrates the creation and execution of a modular Ansible role
to manage baseline Linux system configuration in an automated, idempotent, and reusable manner.

The role is designed to handle common system administration tasks such as:
- Software installation
- User and group management
- Directory structure enforcement
- Git repository management
- System-level configuration (timezone and SSH hardening)


The scope of this assignment is limited to **system configuration** on already-provisioned servers.


--------------------------------------------------
PROJECT STRUCTURE
--------------------------------------------------

![Inventory Configuration](screenshots/00_inventory.png)

    

--------------------------------------------------
INVENTORY CONFIGURATION
--------------------------------------------------

The inventory file defines the managed hosts and connection parameters.

Example inventory file:

[web]
web1 ansible_host=3.237.99.8

[web:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=/home/ubuntu/mykey.pem
ansible_ssh_common_args='-o StrictHostKeyChecking=no'

Screenshot:
![Inventory Configuration](screenshots/01_inventory.png)

--------------------------------------------------
PLAYBOOK ENTRY POINT
--------------------------------------------------

The site.yml file is the entry point of execution and applies the system_manager role
to the target hosts.

site.yml:

- hosts: web
  become: true
  roles:
    - system_manager


--------------------------------------------------
VARIABLE DESIGN
--------------------------------------------------

defaults/main.yml
- Contains configurable behavior (packages, users, directories, repositories, system settings)
- Lowest precedence
- Intended to be overridden per environment if needed

vars/main.yml
- Contains internal role constants (paths, service names)
- Higher precedence
- Not intended to be overridden

--------------------------------------------------
TASK EXECUTION FLOW
--------------------------------------------------

Execution order is controlled through tasks/main.yml:

1. Package installation
2. Group and user management
3. Directory structure creation
4. Git repository cloning
5. System configuration (timezone, SSH)

Each task file is modular and responsible for a single concern.

STEP 1: SYNTAX CHECK
--------------------
Command:
ansible-playbook -i inventory site.yml --syntax-check

Expected Output:
playbook: site.yml

SCREENSHOT:
screenshots/03_syntax_check.png

--------------------------------------------------------------------

STEP 2: DRY RUN (CHECK MODE)
----------------------------
Command:
ansible-playbook -i inventory site.yml --check --diff

Purpose:
- Validate tasks without making changes
- Review expected changes safely

SCREENSHOT:
![Inventory Configuration](screenshots/02_inventory.png)

--------------------------------------------------------------------

STEP 3: PACKAGE MANAGEMENT
--------------------------
Packages defined in defaults/main.yml are ensured to be installed
using the apt module.
SCREENSHOT:

--------------------------------------------------------------------

STEP 4: GROUP MANAGEMENT
------------------------
System groups are created as defined in defaults/main.yml.


--------------------------------------------------------------------

STEP 5: USER MANAGEMENT
-----------------------
System users are created and assigned to appropriate groups.
Selected users are granted sudo access via sudoers.d.


--------------------------------------------------------------------

STEP 6: DIRECTORY STRUCTURE
---------------------------
Required directory paths are created with correct ownership
and permissions using the file module.


--------------------------------------------------------------------

STEP 7: GIT REPOSITORY MANAGEMENT
--------------------------------
Git repositories are cloned to specified locations.
Repositories are cloned only if not already present.


--------------------------------------------------------------------

STEP 8: SYSTEM CONFIGURATION
----------------------------
System-level settings are applied:
- Timezone configuration
- SSH hardening (disable root login and password authentication)

--------------------------------------------------------------------

STEP 9: HANDLER EXECUTION
------------------------
SSH service is restarted only when configuration changes,
using Ansible handlers.


--------------------------------------------------------------------

FINAL PLAYBOOK EXECUTION
------------------------
Command:
ansible-playbook -i inventory site.yml

Expected Output Summary:
- All tasks executed successfully
- No failures
- Changes reported only where required

SCREENSHOT:
![Inventory Configuration](screenshots/03_inventory.png)


--------------------------------------------------------------------

IDEMPOTENCY VERIFICATION
-----------------------
Re-running the playbook results in no additional changes,
confirming idempotent behavior.

SCREENSHOT:
![Inventory Configuration](screenshots/04_inventory.png)



--------------------------------------------------
OUTPUT (TEXT ONLY)
--------------------------------------------------

First run:
- Packages installed
- Users and groups created
- Directories created
- Git repositories cloned
- System settings applied

Second run:
- No changes detected
- changed=0
- failed=0

This confirms idempotent behavior.

--------------------------------------------------
SECURITY CONSIDERATIONS
--------------------------------------------------

- Root SSH login disabled
- SSH password authentication disabled
- Sudo access managed via /etc/sudoers.d
- Correct permissions enforced on sensitive files

--------------------------------------------------
ASSIGNMENT CONCLUSION
--------------------------------------------------

This assignment demonstrates:

- Proper Ansible role structure
- Separation of configuration and logic
- Use of idempotent Ansible modules
- Safe system automation practices
- Extensible and maintainable design

The role can be reused across environments by overriding variables without modifying role logic.

--------------------------------------------------
END OF DOCUMENT
--------------------------------------------------
