The obchord extensions requires the following:

A linux system running
* [PostgreSQL 9](http://www.postgresql.org/) with [plpython](http://www.postgresql.org/docs/9.2/static/plpython.html) installed
* [openBabel](http://openbabel.org/) with python scripting installed
<br>In order to use obchord and the ob.* functions, you must have the openBabel/python scripting language installed.
There is documentation about how to do this at [OpenBabel](http://openBabel.org/).
There may also be synaptics packages (Ubuntu/Debian) or rpm packages (Redhat/CentOS/Fedora/SuSE) to make openBabel installation easier.
* superuser is, most likely, required to modify some postgres and python system files.

The obchord extensions should work on windows or osx systems that have postgreSQL, openBabel and python installed, but this has not been tested.