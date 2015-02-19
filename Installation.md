In order to install obchord, take the following steps.
You should either be logged in as root, or precede each of the commands with sudo.
```
$ make
$ make install
```
In order to use obchord and the ob.* functions, you must have the openBabel/python scripting language installed.
There is documentation about how to do this at http://openbabel.org/
There may also be synatpics packages (Ubuntu/Debian) or rpm packages (Redhat/CentOS/Fedora/SuSE) to make openBabel installation easier.

Then install obchord:
```
$ python setup.py install
```

Next, install the ob.* SQL functions into a new or existing database (e.g. obchord)
```
$ createdb obchord
```
will create a database called obchord.

To install the functions,
you must have the plpythonu language available in your installed postgres.
There are synaptics and rpm packages for this,
or if you compile postgres yourself, use the --with-python option.
You must also have administrator privileges for postgres to do this install.
If your username has enough postgres privilege
```
$ bash installdb obchord
```
otherwise login as a privileged postgres user or do something like this
```
$ sudo -u postgres bash installdb obchord
```
Now, test the new ob.* functions, for example
```
$ psql obchord
obchord=# select ob.cansmiles('c1ccccc1C(=O)NC');
    cansmiles    
-----------------
 CNC(=O)c1ccccc1
(1 row)
```
You can install the functions into an existing database (your-db).
```
$ sudo -u postgres bash installdb _your-db_
```
Now, you should be able to connect to obchord or your-db with the ob.*
extension functions installed.
You can learn more about how to [use](Usage) these functions.

