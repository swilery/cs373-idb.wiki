The following page describes how we setup our **Digital Ocean** server. **Digital Ocean** charges its users a fee for hosting their websites, but if you access **Digital Ocean** through **Github's Education Pack**, https://education.github.com/, **Digital Ocean** provides you with a $50 credit after you enter the token provided by **Github**.

The next step is to setup a **Droplet**, the virtual machine on which the server is actually going to reside. For our purposes, we chose an **Ubuntu** with a **512MB RAM** on **1 CPU** and **20GB SSD**. We declined to add a **SSH key** so a temporary password was e-mailed to us which we had to subsequently change. You have the option of accessing the machine from a terminal on **Digital Ocean** but a better option is to **ssh** into the **Droplet** using `ssh root@Droplet'sIPAddress`. 

Once inside, we did the following to clone our project:
```
cd /var/www/html
git clone https://github.com/username/repo.git
```
The subsequent setup, creation of **flask**, and configuration **virtual host** are all done by following https://github.com/brpowell/flask-example/wiki/Hosting-on-Digital-Ocean to the teeth.

Next, we registered a domain name on **Namecheap**. This process is pretty straight forward. We then added the name into **Digital Ocean** and created the following two `CNAME records`:
```
Name: *    IP: OurDomainName
Name: www  IP: OurDomainName
```
However, we had to login into our account in the noneducational version of **Namecheap** and add the following three nameservers to our domain:
```
ns1.digitalocean.com
ns2.digitalocean.com
ns3.digitalocean.com
```
This information takes a while to propagate, from half an hour to two days. 

Afterward, we modified `/etc/apache2/ports.conf`, changing `Listen 80` to `Listen 8080` and modified `/etc/apache2/sites-available/cs373-idb.conf`, changing `<VirtualHost *:80>` to `<VirtualHost *:8080>`. This way, **apache2** listens on a port different from **80** so that our **flask** application can use that port. Restarting `apache2` was the final action.

### PostgreSQL

The following describes the set up of PostgreSQL on a DigitalOcean server running on a Ubuntu 16.04 LTS. 

The process of installing PostgreSQL is straight forward and requires a minimal number of commands in order to get started. 
Using the `apt` packaging system: 
    
    sudo apt-get update
    sudo apt-get install postgresql 

Upon installation, the system automatically creates a user account called postgres. This account is associated to the default PostgreSQL role. In order to use PostgreSQL, switch to the postgres account:
   
    sudo -i -u postgres

In order to run PostgreSQL through the shell, enter `psql`. This will allow you to interact directly with the database. 

It is possible to monitor the tables and their contents through `psql`. to list the tables, type `\d`, in order to  list the list the contents of a table, type `dt`.

Before the is able to interact directly with the server, we needed to update two configuration files in order to route the requests to the right address and post.

In `postgresql.conf`, we added the following line 

    listen_addresses = '*'

In `pg_hba.conf`, we added the following line

    host all all 0.0.0.0/0 md5

###flask interaction with the data base