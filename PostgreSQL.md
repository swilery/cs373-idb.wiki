The following describes the set up of PostgreSQL on a DigitalOcean server running on a Ubuntu 16.o4 LTS. 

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