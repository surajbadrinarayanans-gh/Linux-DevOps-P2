# Linux DevOps Project:

---

#### Project Introduction:

In this hands-on project, I built and configured a production-style 3-tier application architecture using Linux virtual machines, consisting of an Nginx web server, a Python backend service managed with systemd, and a PostgreSQL database server. This helped me understand how different layers of an application communicate in a real multi-server environment.

I secured the infrastructure by implementing SSH key-based authentication, managing users and permissions, and configuring network segmentation using iptables firewall rules between the web, application, and database servers. I also automated PostgreSQL backups using cron and managed log growth using logrotate to simulate real operational tasks.

Additionally, I explored Linux storage and system administration by implementing Logical Volume Manager (LVM) for flexible storage management and experimenting with shared storage concepts using NFS. Along the way, I practiced troubleshooting common issues such as DNS failures, firewall misconfigurations, and disk space problems, strengthening my practical Linux administration skills.

#### Project Architecture:

![1773212757048](image/README/1773212757048.png)

---

#### Step 1 - Creating the Servers:

![1773135629728](image/README/1773135629728.png)

Here I am launching the VMs using multipass (command line tool to spin up ubuntu vms).

![1773135615959](image/README/1773135615959.png)

I am now verifying the creating of those VMs that I just created.

![1773135973327](image/README/1773135973327.png)

---

#### Step 2: Connectivity between Servers:

Setting the hostname to the respective server's logic. BY default the hostname will be ubuntu so setting the hostname is a good practice.

![1773136496097](image/README/1773136496097.png)

Adding the Host records in the /etc/hosts file so that communication verification between the servers can be done by using the hostname instead of an IP address.

![1773136708945](image/README/1773136708945.png)

The app server can reach the web server and the db server. Similarly all the servers can reach one another.

Debugging idea:

If the host is unreachable or can't get connected, we must also check the /etc/hosts file to see if IP of the servers is properly matched with their hostname.

---

#### Step 3 - First Incident:

Scenario: Imagine that we get an ALERT of high Disk usage in the web-server.

- Website is slow.
- Logs are not writing properly.
- Services are crashing.

![1773137505292](image/README/1773137505292.png)

df -h: This is used to see the % used memory in the disk. If it is higher than 90% its a risk to the server.

![1773137712707](image/README/1773137712707.png)

- Gives the disk usage.
- Sorts it by descending order of memory usage.
- Returns the top 5 disk consuming processes.

The /var file is the folder where all logs related to the applications are stored in the respective sub-folders.

---

#### Step 4 - Stimulate Huge Logs

![1773137934144](image/README/1773137934144.png)

Let us consider that the nginx is running on this server and all the logs are stored under /var/log/nginx path.

I am creating a file allocation of size 1.0 GB so that the logs are full and we can furthue deep dive into the issue.

![1773138165761](image/README/1773138165761.png)

![1773138091837](image/README/1773138091837.png)

![1773138364055](image/README/1773138364055.png)

Here instead of using a rm command (rm deletes the file completely so furthur logging of the nginx application breaks and also the process still holds the file descriptor and disk space is not freed immediately) I am using a truncate command to reduce the size to 0.

---

#### Step 5 - Installing the Web Server:

![1773139243243](image/README/1773139243243.png)

Installing the nginx application using the apt package manager for ubuntu.

![1773139283560](image/README/1773139283560.png)

The nginx service is now running fine.

![1773139380198](image/README/1773139380198.png)

curling the service so that we can see the default home page of nginx service.

![1773140602295](image/README/1773140602295.png)

Testing the connection from app-server to access the web-server and the connection is successful.

---

#### Step 6 - Creating the Application Logic:

![1773141436980](image/README/1773141436980.png)

Creating the app.py under the /app folder.

![1773141483939](image/README/1773141483939.png)

Executing and running the application.

![1773141636061](image/README/1773141636061.png)

Testing the endpoint of the application. It is working as expected.

![1773141707190](image/README/1773141707190.png)

![1773141743595](image/README/1773141743595.png)

Testing the connectivity from web server to app server. and the connection is successful.

![1773157403692](image/README/1773157403692.png)

Creating a Service file for python application so that we dont have to manually run the application each time.

Service file path: "**/etc/systemd/system/app.service**"

![1773157557936](image/README/1773157557936.png)

The service is failing because in the app.service I have given multi-user.target as the run level but my mode is graphical.target

![1773157857376](image/README/1773157857376.png)

Now the service is up and running.

---

#### Step 7 - Configuring Nginx as Reverse Proxy:

The web-server is now serving static webpage of nginx. But it must forward the request to the backend service.

This is known as reverse proxy. The nginx server is acting like a jump box which gets the request from the users and internally forwards it to the backend application.

![1773158347931](image/README/1773158347931.png)

Editing the "/etc/nginx/sites-available/default" file so that the reverse proxy is configured.

![1773158458448](image/README/1773158458448.png)

Testing the connection of frontend and backend.

![1773158550290](image/README/1773158550290.png)

Trying to access web-server and successfully got the output of the backend logic. Therefore the reverse proxy is properly configured.

---

#### Step 8 - Configuring Database

![1773158859231](image/README/1773158859231.png)

Installing the postgres and verifying the service.

Postgres will run as a separate Linux user so I will be switching to it to create Database and Tables.

![1773160010818](image/README/1773160010818.png)

Creating the database in the interactive mode.

![1773160487778](image/README/1773160487778.png)

When postgres starts up, it only listens for connections coming from local_host. I am adding all interfaces so that it can listen to the backend service.

Path: "/etc/postgresql/*/main/postgresql.conf"

![1773161867843](image/README/1773161867843.png)

Allowing the app-server IP to communicate with the db-server.

Path: "/etc/postgresql/*/main/pg_hba.conf"

![1773162309482](image/README/1773162309482.png)

Setting the passeord for postgres server.

![1773162881539](image/README/1773162881539.png)

Backend server can now connect to the database to write furthur data.

---

#### Step 9 - Backend and Database Connection:

![1773163164468](image/README/1773163164468.png)

Installing python - postgre connection driver to connect backend logic with the database.

![1773163287699](image/README/1773163287699.png)

Replacing the backend logic so that an endpoint is created to store in the database. This logic acts as a bridge between the web server and the DB server.

![1773163899267](image/README/1773163899267.png)

Restarting the app service and testing the connection between the app-server and the db-server.

The application is successfully connected to the database now.

![1773163965078](image/README/1773163965078.png)

The web-server can connected to backend and the backend can connect to database and the response from the database is sent back to backend and inturn to web-server.

The 3 Tier Architecture is achieved successfully.

---

# Linux Administration on the Application:

#### Requirement 1 - User management:

We will be creating 2 users who will be working as backend developers in the app-server.

![1773165957077](image/README/1773165957077.png)

![1773165994609](image/README/1773165994609.png)

Creating alice and bob as users for the system. The user information is available under /etc/passwd.

- /etc/passwd : Contains users information of the system.
- /etc/group: Contains all groups in the system.
- /etc/shadow: Contains the hashes of all passwords in the system.

We have the codes under the home directory of ubuntu which only the ubuntu user can access. so we will create a group that helps to share code among the users in the group.

![1773166554658](image/README/1773166554658.png)

Creating the group and adding the developers to that group.

![1773166632414](image/README/1773166632414.png)

The app folder was previously owned by ubuntu user. Now the app folder is owned by developers group.

![1773168170158](image/README/1773168170158.png)

If alice creates a new file inside /app, we want it to automatically belong to  developers group. s is the SetGID that automatically assigns the group as the owner if a developer creates a new file under /app.

![1773168621540](image/README/1773168621540.png)

Confirming all the permissions that we gave above. Now when alice is creating a file it developers group owns it.

#### Requirement 2 - SSH Login Instead of Passwords:

By default multipass environment has the password authentication from the main host system diabled. I am enabling it first so that I can access alice server from my mac terminal itself.

![1773198950982](image/README/1773198950982.png)

![1773199070969](image/README/1773199070969.png)

Generating key pair in my mac terminal so that I can ssh into the alice@app-server.

![1773199345343](image/README/1773199345343.png)

The ssh Handshake:

- The private and the public keys are generated in the local machine.
- The public key is saved in alice@app-server.
- The authentication message is sent from the local machine.
- The server creates a random message and "locks" it using the public key.
- The client uses the private key to decypt the message.
- The laptop sends the decrypted message back to the server and if it matches then the host is authenticated.

![1773199977687](image/README/1773199977687.png)

Doing the same for bob@app-server.

![1773200041801](image/README/1773200041801.png)

Can succussfully login to bob@app-server through ssh connection.

![1773201332210](image/README/1773201332210.png)

Disabling the passwordAuthentication in the /etc/ssh/sshd_config and adding the users bob alice and ubuntu so that only they can ssh into the server.

---

#### Requirement 3 - Implementing Firewall Rules:

![1773202513029](image/README/1773202513029.png)

Allowing ports 22, 80 for tcp on web-server. The incoming traffic must be aloowed to exit explicitely so the first command is used.

![1773202776864](image/README/1773202776864.png)

Creating the firewall rules for the app-server.

![1773202956509](image/README/1773202956509.png)

Creating the firewall rules for the db-server such that only the app-server can connect or talk to db-server.

Now all the firewall rules are stateless. They will get deleted when the server crashes or restarts. So I will be making it stateful.

Because of the firewall rule updates in the individual server, the DNS resolution broke and therefore could not install the iptables-persistent command.

![1773204159459](image/README/1773204159459.png)

After adding a publicly known DNS server (8.8.8.8) in /etc/resolv.conf, the package can now be downloaded and they can be made persistent in the following UI.

![1773204075815](image/README/1773204075815.png)

#### Requirement 4 - Automated Database Backups:

![1773204364290](image/README/1773204364290.png)

Creating the directory and adding ownership permissions to the directory and verifying the ownership.

![1773204572729](image/README/1773204572729.png)

Creating the backup file that stores all the backups of the db.

![1773204703506](image/README/1773204703506.png)

![1773204669185](image/README/1773204669185.png)

Cron job:  minute  hour  day  month  weekday (In this example it runs the backup everyday at 2:00 am).

#### Requirement  5 - Log Rotation:

The log rotation is done by default by the system globally to all system and services logs and also nginx by default has a log rotation policy.

![1773205318897](image/README/1773205318897.png)

Everyday the rotation of log is done and it renames the previous day's name as access.log.1 and current day's log is named as access.log

![1773205395088](image/README/1773205395088.png)

#### Requirement 6 - Storage Management:

Linux Storage Structure:

Physical Disk → Partition → Physical Volume (PV) → Volume Group (VG) → Logical Volume (LV) → Filesystem → Mounted Directory

Disk (/dev/sdb) → Partition (/dev/sdb1) → PV → VG (data-vg) → LV (app-data) → Filesystem → Mounted at /data

- LVM is used to expand the storage without giving a downtime to the application.
- This abstraction helps us to use specific storage sizes for specific applications.
- This can also be used to take snapshots so that the previous updates or versions of the storage are not lost.

![1773206536713](image/README/1773206536713.png)

Inspecting the storage and blocks in the app-server.

![1773206569956](image/README/1773206569956.png)

Since this is a VM we are simulating a disk - turning up the loopback interface so that the disk is plugged into the system and verifying the creation of the dummy disk.

![1773207121734](image/README/1773207121734.png)

Creating:

- Physical Volume
- Volume Group
- Logical Volume

![1773207170184](image/README/1773207170184.png)

Attaching a file system to the logical volume.

![1773207212813](image/README/1773207212813.png)

The Logical Volume is successfully mounted on a folder "/data".

#### Requirement 7 - Extend Storage Without Downtime:

![1773207687616](image/README/1773207687616.png)

Now we are extending the logical volume and also the filesystem because it does not grow automatically with lv extension.

#### Requirement 8 - NFS for Shared Backup Storage:

Installing the package "**sudo** apt install nfs-kernel-server **-y".**

![1773210838060](image/README/1773210838060.png)

Exporting the backup folder so that It can be used my the app-server in the same network.

![1773210905660](image/README/1773210905660.png)

Verifying the export.

Installing nfs client on the app-server using the command "sudo apt install nfs-common -y".

![1773211396717](image/README/1773211396717.png)

Adding the firewall rules so that the nfs can use the appropriate ports for file storage.

Therefore the nfs is now used as a shared storage to store db backups, logs and can be accessed across the network.

---
