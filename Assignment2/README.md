ANSIBLE ASSIGNMENT 2
Nginx, Apache, Reverse Proxy, Website Rotation (Ad-Hoc Only)
============================================================

------------------------------------------------------------
OBJECTIVE
------------------------------------------------------------
The objective of this assignment is to use Ansible ad-hoc commands
to configure multiple worker nodes in a controlled, production-like
manner. The assignment covers:

- Installing and configuring Nginx on more than two servers
- Ensuring Nginx log files do not exceed 1 GB
- Hosting multiple team member websites
- Automatically rotating website content every 2 hours
- Installing Apache web server
- Configuring Nginx as a reverse proxy to Apache
- Performing rolling updates (one node at a time)
- Demonstrating Ansible execution strategies
- Using ONLY Ansible ad-hoc commands (no playbooks)

------------------------------------------------------------
INVENTORY CONFIGURATION
------------------------------------------------------------
Inventory file used for this assignment:

[workers]
web1 ansible_host=192.168.1.101
web2 ansible_host=192.168.1.102
web3 ansible_host=192.168.1.103

------------------------------------------------------------
ASSIGNMENT CONSTRAINTS
------------------------------------------------------------
- Minimum 3 worker nodes
- Rolling updates (one worker at a time)
- Website rotation interval: 2 hours
- Nginx log size limit: 1 GB

------------------------------------------------------------
TASK 1: INSTALL NGINX (ONE NODE AT A TIME)
------------------------------------------------------------
COMMAND:
ansible all -i inventory -b -m apt -a "name=nginx state=present update_cache=yes" --forks=1

OUTPUT:
Nginx installed successfully on each worker node sequentially.

SCREENSHOT:
![Nginx Installation](screenshots/01_nginx_install.png)








![Nginx Installation](screenshots/01_nginx_version.png)


------------------------------------------------------------
TASK 2: CONFIGURE NGINX LOG ROTATION (MAX 1GB)
------------------------------------------------------------
COMMAND:
ansible all -i inventory -b -m shell -a "cat << 'EOF' > /etc/logrotate.d/nginx
/var/log/nginx/*.log {
    size 1G
    rotate 5
    compress
    delaycompress
    missingok
    notifempty
    create 0640 www-data adm
    sharedscripts
    postrotate
        systemctl reload nginx > /dev/null 2>&1 || true
    endscript
}
EOF
"


OUTPUT:
Log rotation configured successfully. Nginx logs will not exceed 1GB.

SCREENSHOT:
![Nginx Log Rotation](screenshots/02_nginx_logrotate.png)

------------------------------------------------------------
TASK 3: CREATE TEAM MEMBER WEBSITES
------------------------------------------------------------
Team Members:
- Tanya
- Heena

Directories:
- /var/www/tanya
- /var/www/heena

COMMAND:
ansible all -i inventory -b -m file -a "path=/var/www/tanya state=directory"
ansible all -i inventory -b -m file -a "path=/var/www/heena state=directory"

OUTPUT:
Website directories created successfully.

SCREENSHOT:
![Website Directories](screenshots/03_website_directories.png)
![Website Directories](screenshots/04_website_directories.png)

------------------------------------------------------------
TASK 4: ADD WEBSITE CONTENT
------------------------------------------------------------
COMMAND:
ansible all -i inventory -b -m shell -a "
echo 'Tanya Website' > /var/www/tanya/index.html
"
ansible all -i inventory -b -m shell -a "
echo 'Heena Website' > /var/www/heena/index.html
"


OUTPUT:
Website content deployed for all team members.

SCREENSHOT:
![Website Content](screenshots/04_website_content.png)

![Website Content](screenshots/05_website_content.png)


------------------------------------------------------------
TASK 5: CREATE COMMON SYMLINK
------------------------------------------------------------

COMMAND:
ansible all -i inventory -b -m file -a "src=/var/www/tanya dest=/var/www/current state=link force=yes"

EXPLANATION:
- src=/var/www/tanya
  This is the source directory containing Tanya’s website files.
  Initially, Tanya’s website must be shown for the first 2 hours.

- dest=/var/www/current
  This is a common path that Nginx will always use as its document root.
  Nginx does not directly point to Tanya or Heena directories.

- state=link
  This tells Ansible to create a symbolic (soft) link instead of a file or directory.

- force=yes
  Ensures that if the symlink already exists, it will be replaced safely.
  This makes the command idempotent and safe to re-run.

DESCRIPTION:
This step creates a symbolic link named /var/www/current that initially points
to /var/www/tanya. Nginx always serves content from /var/www/current, and the
actual website is changed later by switching this symlink.

SCREENSHOT:
![Create Common Symlink](screenshots/10_create_symlink.png)

------------------------------------------------------------
TASK 6: CONFIGURE NGINX WEBSITE (VIRTUAL HOST)
------------------------------------------------------------

COMMAND:
ansible all -i inventory -b -m shell -a "cat << 'EOF' > /etc/nginx/sites-available/eklavya
server {
    listen 80;
    server_name eklavya.opstree.com;
    root /var/www/current;
    index index.html;
}
EOF
"

EXPLANATION:
- /etc/nginx/sites-available/eklavya
  This file defines an Nginx virtual host configuration.
  Files in sites-available are not active by default.

- listen 80
  Configures Nginx to listen for HTTP requests on port 80.

- server_name eklavya.opstree.com
  Specifies the domain name for which this virtual host will respond.

- root /var/www/current
  Sets the document root to the common symlink path.
  This allows dynamic switching of website content without changing Nginx config.

- index index.html
  Defines index.html as the default file to be served.

DESCRIPTION:
This step configures an Nginx virtual host for the Eklavya team domain.
Nginx is instructed to always serve content from /var/www/current, enabling
automatic website rotation using a symbolic link.

SCREENSHOT:
![Nginx Virtual Host Configuration](screenshots/11_nginx_virtual_host.png)
![Nginx Virtual Host Configuration](screenshots/10_nginx_virtual_host.png)


------------------------------------------------------------
TASK 7: DEPLOY WEBSITE ROTATION SCRIPT
------------------------------------------------------------


DESCRIPTION:
This step deploys a shell script on all worker nodes that is responsible
for switching the active website every 2 hours. The script updates the
symbolic link /var/www/current to point alternately to the Tanya and
Heena website directories.

The script is deployed using Ansible ad-hoc commands and placed at
/usr/local/bin/rotate_website.sh. This location is used because it is
intended for custom administrator scripts and is accessible system-wide.

The script logic works as follows:
- It checks the current target of the /var/www/current symbolic link
- If the link points to the Tanya website, it switches to the Heena website
- If the link points to the Heena website, it switches back to the Tanya website
- The link is replaced forcefully to ensure safe and repeatable execution

This script enables website rotation without modifying Nginx or Apache
configuration files and without restarting any services.

The script is later executed automatically by a cron job configured in
the next step.


COMMAND:
ansible all -i inventory -b -m shell -a "
cat << 'EOF' > /usr/local/bin/rotate_website.sh
#!/bin/bash

if [ \"\$(readlink /var/www/current)\" = \"/var/www/tanya\" ]; then
    ln -sfn /var/www/heena /var/www/current
else
    ln -sfn /var/www/tanya /var/www/current
fi
EOF
"

ansible all -i inventory -b -m shell -a "chmod +x /usr/local/bin/rotate_website.sh"

SCREENSHOT:
![Website Rotation Cron](screenshots/10_website_rotation.png)




------------------------------------------------------------
TASK 8: CONFIGURE WEBSITE ROTATION (EVERY 2 HOURS)
------------------------------------------------------------
Description:
- First 2 hours: Tanya website is displayed
- Next 2 hours: Heena website is displayed
- Rotation continues automatically

COMMAND:
ansible all -i inventory -b -m cron -a "name='Website Rotation' minute=0 hour='*/2' job='/usr/local/bin/rotate_website.sh'"


OUTPUT:
Cron job created. Website rotation scheduled every 2 hours.

SCREENSHOT:
![Website Rotation Cron](screenshots/05_website_rotation.png)

------------------------------------------------------------
TASK 9: INSTALL APACHE WEB SERVER
------------------------------------------------------------
COMMAND:
ansible all -i inventory -b -m apt -a "name=apache2 state=present update_cache=yes" --forks=1

OUTPUT:
Apache installed successfully on all worker nodes sequentially.

SCREENSHOT:
![Apache Installation](screenshots/06_apache_install.png)

------------------------------------------------------------
TASK 10: CONFIGURE APACHE TO RUN ON PORT 8080
------------------------------------------------------------
COMMAND:
ansible all -i inventory -b -m replace -a "path=/etc/apache2/ports.conf regexp='^Listen 80$' replace='Listen 8080'"


OUTPUT:
Apache configured to listen on port 8080.

NOTE:
Apache serves the website content from /var/www/current.
Nginx does not serve static files directly in the final setup.
Instead, Nginx acts only as a reverse proxy and forwards all
HTTP requests to Apache running on port 8080.

Apache reads the same /var/www/current directory, which is
dynamically switched between Tanya and Heena using a symbolic link.


SCREENSHOT:
![Apache Port Change](screenshots/07_apache_port.png)

------------------------------------------------------------
TASK 11 : CONFIGURE APACHE DOCUMENT ROOT
------------------------------------------------------------

COMMAND:
ansible all -i inventory -b -m replace -a "path=/etc/apache2/sites-available/000-default.conf regexp='DocumentRoot .*' replace='DocumentRoot /var/www/current'"


OUTPUT:
Apache configured to serve content from /var/www/current.

![Apache Port Change](screenshots/044_apache_port.png)



------------------------------------------------------------
TASK 12: CONFIGURE NGINX AS REVERSE PROXY TO APACHE
------------------------------------------------------------
Description:
User -> Nginx (Port 80) -> Apache (Port 8080)

NOTE:
This step replaces the earlier static Nginx configuration.
After this point, Nginx no longer serves files directly.
It only forwards requests to Apache.


COMMAND:
ansible all -i inventory -b -m shell -a "cat << 'EOF' > /etc/nginx/sites-available/eklavya
server {
    listen 80 default_server;
    server_name eklavya.opstree.com _;
    
    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
    }
}
EOF
"


OUTPUT:
Nginx configured as reverse proxy to Apache.

SCREENSHOT:
![Reverse Proxy Configuration](screenshots/08_reverse_proxy.png)

------------------------------------------------------------
TASK 13: RESTART SERVICES
------------------------------------------------------------
COMMAND:
ansible all -i inventory -b -m shell -a "nginx -t"
ansible all -i inventory -b -m service -a "name=nginx state=reloaded"
ansible all -i inventory -b -m service -a "name=apache2 state=restarted"


OUTPUT:
Nginx and Apache services restarted successfully.


------------------------------------------------------------
TASK 14: Local DNS
------------------------------------------------------------
Local DNS was configured using the hosts file to map
eklavya.opstree.com to the worker node IP address.




SCREENSHOT:
![Service Restart](screenshots/10_service_restart.png)

------------------------------------------------------------
ANSIBLE STRATEGY USAGE
------------------------------------------------------------
Linear Strategy (Default):
- Tasks executed sequentially across all hosts

Rolling Update:
- Implemented using --forks=1

Free Strategy Simulation:
- Implemented using --forks=2

COMMAND EXAMPLES:
ansible workers -m ping --forks=1
ansible workers -m ping --forks=2

OUTPUT:
Worker nodes updated in a controlled and sequential manner.

------------------------------------------------------------
CONCLUSION
------------------------------------------------------------
This assignment demonstrates real-world Ansible usage using ad-hoc
commands to manage multiple servers. It covers service installation,
log management, automated website rotation, reverse proxy setup, and
rolling update strategies while ensuring high availability and
production-safe deployment practices.

------------------------------------------------------------
END OF README
------------------------------------------------------------
