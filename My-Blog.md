# hello
I am using this as my blog.

- steps to install postgresql on linux.
./configure
 make 
 su 
 make install
 adduser postgres
 mkdir -p /usr/local/pgsql/data
chown postgres /usr/local/pgsql/data
su - postgres
/usr/local/pgsql/bin/initdb -D /usr/local/pgsql/data
/usr/local/pgsql/bin/postgres -D /usr/local/pgsql/data >logfile 2>&1 &
/usr/local/pgsql/bin/createdb test
/usr/local/pgsql/bin/psql test

- be sure you have the postgres command.
if you try install from repos. those are needed.
postgres
postgres-server
postgres-devel

after we installed "postgres-server", we will have user postgres.
- mkdir -p /usr/local/pgsql/data
- login postgres and do those commands we mentioned above.
from "su - postgres" to start.




