ANSIBLE ASSIGNMENT - 1

USER & PROJECT MANAGEMENT SYSTEM (AD-HOC COMMANDS ONLY)

------------------------------------------------------------

INVENTORY CONFIGURATION

Inventory file used:

[web]
web1 ansible_host=<18.205.41.113>

[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=/home/ubuntu/mvn2.pem
ansible_ssh_common_args='-o StrictHostKeyChecking=no'

Screenshot:
![Inventory Configuration](screenshots/01_inventory.png)

------------------------------------------------------------

CONNECTIVITY VERIFICATION

Command:
ansible web -i inventory -m ping

Screenshot:
![Ping Verification](screenshots/02_ping.png)

------------------------------------------------------------

GROUP CREATION

Command:
ansible web -i inventory -b -m group -a "name=dev-team state=present"
ansible web -i inventory -b -m group -a "name=devops-team state=present"
ansible web -i inventory -b -m group -a "name=admin-group state=present"

Screenshot:
![Group Creation](screenshots/03_groups.png)

------------------------------------------------------------

USER CREATION - DEVELOPMENT TEAM

Command:
ansible web -i inventory -b -m user -a "name=dev1 uid=2000 groups=dev-team shell=/bin/bash state=present"
ansible web -i inventory -b -m user -a "name=dev2 uid=2001 groups=dev-team shell=/bin/bash state=present"
ansible web -i inventory -b -m user -a "name=dev3 uid=2002 groups=dev-team shell=/bin/bash state=present"

Screenshot:
![Dev Team Users](screenshots/04_dev_users.png)

------------------------------------------------------------

USER CREATION - DEVOPS TEAM

Command:
ansible web -i inventory -b -m user -a "name=ops1 uid=2003 groups=devops-team shell=/bin/zsh state=present"
ansible web -i inventory -b -m user -a "name=ops2 uid=2004 groups=devops-team shell=/bin/zsh state=present"
ansible web -i inventory -b -m user -a "name=ops3 uid=2005 groups=devops-team shell=/bin/zsh state=present"

Screenshot:
![DevOps Team Users](screenshots/05_devops_users.png)

------------------------------------------------------------

USER CREATION - ADMIN GROUP

Command:
ansible web -i inventory -b -m user -a "name=admin1 uid=2006 groups=admin-group shell=/bin/bash state=present"
ansible web -i inventory -b -m user -a "name=admin2 uid=2007 groups=admin-group shell=/bin/bash state=present"
ansible web -i inventory -b -m user -a "name=admin3 uid=2008 groups=admin-group shell=/bin/bash state=present"

Screenshot:
![Admin Users](screenshots/06_admin_users.png)

------------------------------------------------------------

PASSWORD POLICY CONFIGURATION
Command:
ansible web -i inventory -b -m shell -a "
for u in dev1 dev2 dev3 ops1 ops2 ops3 admin1 admin2 admin3; do
  chage -M 90 \$u
done
"


Screenshot:
![Password Policy](screenshots/07_password_policy.png)

------------------------------------------------------------

SUDO CONFIGURATION

Admin Group Configuration:
%admin-group ALL=(ALL) NOPASSWD:ALL

DevOps Team Configuration:
%devops-team ALL=(ALL) NOPASSWD:/bin/systemctl

Command:

ansible web -i inventory -b -m shell -a "echo '%admin-group ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/admin-group && chmod 0440 /etc/sudoers.d/admin-group"


Screenshot:
![Sudo Configuration](screenshots/08_sudo.png)

------------------------------------------------------------

DIRECTORY STRUCTURE CREATION

Directories Created:
/
├── teams
├── projects
├── shared
├── archive
├── admin
└── home
    ├── dev1/workspace
    ├── dev2/workspace
    ├── ops1/workspace
    └── admin1/workspace
 
 Command : ansible web -i inventory -b -m shell -a "
for d in /teams /projects /shared /archive /admin; do
  mkdir -p \$d
done

for u in dev1 dev2 dev3 ops1 ops2 ops3 admin1 admin2 admin3; do
  mkdir -p /home/\$u/workspace
  chown \$u:\$u /home/\$u/workspace
done
"

Screenshot:
![Base Directories](screenshots/09_directories.png)

------------------------------------------------------------

PROJECT DIRECTORIES

Projects:
 WebApp
 API
 Mobile

Location:
 /projects/WebApp
 /projects/API
 /projects/Mobile

 Command:ansible web -i inventory -b -m shell -a "
for p in WebApp API Mobile; do
  mkdir -p /projects/\$p
done
"

Screenshot:
![Project Directories](screenshots/10_projects.png)


--------------------------------------------------
1. PERSONAL WORKSPACE
--------------------------------------------------

Requirement:
- Owner : Full access
- Team  : Read-only access
- Others: No access

Directory Structure:
- /home/<user>/workspace

COMMAND:
ansible web -i inventory -b -m shell -a "
for u in dev1 dev2 dev3 ops1 ops2 ops3 admin1 admin2 admin3; do
  chmod 750 /home/\$u/workspace
done
"


VERIFICATION (ANSIBLE AD-HOC):
ansible web -i inventory -b -m shell -a "ls -ld /home/*/workspace"

SCREENSHOT:
![Personal Workspace Permissions](screenshots/01_personal_workspace.png)

--------------------------------------------------
2. TEAM DIRECTORIES
--------------------------------------------------

Requirement:
- Owning Team  : Full access
- Other Team   : Read-only access
- Admin Group  : Read-only access

Directories:
- /teams/dev
- /teams/devops

COMMAND:
ansible web -i inventory -b -m shell -a "
mkdir -p /teams/dev /teams/devops

chown :dev-team /teams/dev
chmod 770 /teams/dev
setfacl -m g:devops-team:rx /teams/dev
setfacl -m g:admin-group:rx /teams/dev

chown :devops-team /teams/devops
chmod 770 /teams/devops
setfacl -m g:dev-team:rx /teams/devops
setfacl -m g:admin-group:rx /teams/devops
"

VERIFICATION (ANSIBLE AD-HOC):
ansible web -i inventory -b -m shell -a "getfacl /teams/dev /teams/devops"

SCREENSHOT:
![Team Directory Permissions](screenshots/02_team_directories.png)

--------------------------------------------------
3. SHARED RESOURCES
--------------------------------------------------

Requirement:
- All teams : Read and write access

Directory:
- /shared

COMMAND:
ansible web -i inventory -b -m shell -a "
mkdir -p /shared
chmod 770 /shared
setfacl -m g:dev-team:rwX /shared
setfacl -m g:devops-team:rwX /shared
setfacl -m g:admin-group:rwX /shared
"

VERIFICATION (ANSIBLE AD-HOC):
ansible web -i inventory -b -m shell -a "getfacl /shared"

SCREENSHOT:
![Shared Resources Permissions](screenshots/03_shared_resources.png)

--------------------------------------------------
4. ARCHIVE
--------------------------------------------------

Requirement:
- All users : Read-only access

Directory:
- /archive

COMMAND:
ansible web -i inventory -b -m shell -a "
mkdir -p /archive
chmod -R 555 /archive
"

VERIFICATION (ANSIBLE AD-HOC):
ansible web -i inventory -b -m shell -a "ls -ld /archive"

SCREENSHOT:
![Archive Permissions](screenshots/04_archive.png)

--------------------------------------------------
5. ADMIN AREA
--------------------------------------------------

Requirement:
- admin-group : Full access
- dev-team    : Read-only access
- devops-team : Read-only access

Directory:
- /admin

COMMAND:
ansible web -i inventory -b -m shell -a "
mkdir -p /admin
chown :admin-group /admin
chmod 770 /admin
setfacl -m g:dev-team:rx /admin
setfacl -m g:devops-team:rx /admin
"

VERIFICATION (ANSIBLE AD-HOC):
ansible web -i inventory -b -m shell -a "getfacl /admin"

SCREENSHOT:
![Admin Directory Permissions](screenshots/05_admin_directory.png)


------------------------------------------------------------

END OF ASSIGNMENT
