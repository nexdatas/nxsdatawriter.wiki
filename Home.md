# NexDaTaS #

This repository contains

  * [Nexus Data Writer](.#nexus-data-writer) implemented as a Tango server
  * [Configuration Tool](.#nxs-component-designer) written in PyQt , NXS Component Designer
  * [Configuration Server](.#nxs-configuration-server) implemented as a Tango server on a MySQL database
  * [Nexus Command-line tools](.#nexus-tools) provides fast access to Configuration Server and Data Writer from command-line interface
  * Simple examples of configuration files and control clients


[To install Debian packages ...](.#install-debian-packages)

Authors: _Jan Kotański, Eugen Wintersberger, Halil Pasic, Maria-Teresa Núñez-Pardo-de-Vera_

## Nexus Data Writer ##


### Introduction ###

NexDaTaS is a Tango server which allows to store NeXuS Data in H5 files.

The server provides storing data from other Tango devices, various databases as well as
passed by a user client via JSON strings.

### Installation from sources ###

Install the dependencies:

> [pni-libraries](http://code.google.com/p/pni-libraries/),
> [PyTango](http://www.tango-controls.org/static/PyTango/latest/doc/html/index.html),
> [numpy](http://sourceforge.net/projects/numpy/)

Download the latest NexDaTaS version from

> [NexDaTaS](https://github.com/jkotan/nexdatas)

and extract the sources.

One can also download the lastest version directly from the git repository by
```
git clone https://github.com/jkotan/nexdatas
```

Next, run the installation script
```
$ python setup.py install
```


### Technical details ###

  * [Project goals](https://github.com/jkotan/nexdatas/wiki/project_goals)

  * [Details](https://github.com/jkotan/nexdatas/wiki/Design)
    * [Introduction](https://github.com/jkotan/nexdatas/wiki/Design)
    * [General overview](https://github.com/jkotan/nexdatas/wiki/Design#General_overview_-_the_importance_of_the_client)
    * [NXDL extensions](https://github.com/jkotan/nexdatas/wiki/Design#NXDL_extensions_for_data_sources)
    * [Client code](https://github.com/jkotan/nexdatas/wiki/Design#Client_code)
    * [Sequence diagrams](https://github.com/jkotan/nexdatas/wiki/Design#Sequence_diagrams)






## NXS Component Designer ##


### Introduction ###

![http://wiki.nexdatas.googlecode.com/git/files/component_designer.png](http://wiki.nexdatas.googlecode.com/git/files/component_designer.png)

Component Designer is a GUI configuration tool dedicated to create components as well as datasources which constitute the XML configuration strings of Nexus Data Writer (NXS). The created XML elements can be saved in the extended Nexus XML format in Configuration Tango Server or in disk files.

### Installation from sources ###

Install the dependencies:

> [PyQt4](http://www.riverbankcomputing.co.uk/software/pyqt/download/),
> [PyTango](http://www.tango-controls.org/static/PyTango/latest/doc/html/index.html) (optional)

PyTango is only needed if one wants to use [Configuration Server](#NXS_Configuration_Server.md)

Download the latest NXS Configuration Tool version from

> [NXS Component Designer](https://github.com/jkotan/nexdatas.configtool)

and extract the sources.

One can also download the lastest version directly from the git repository by
```
git clone https://github.com/jkotan/nexdatas.configtool/
```

Next, run the installation script
```
$ python setup.py install
```
and
```
$ nxscomp_designer
```
to run the tool.

## NXS Configuration Server ##


### Introduction ###

NXS Configuration Server is a Tango Server with its implementation based on a MySQL database. It allows to store XML configuration datasources and components. It also gives possibility to select mandatory components and perform the process of component merging.


### Installation from sources ###

Install the dependencies:

> [MySQLdb](http://sourceforge.net/projects/mysql-python/),
> [PyTango](http://www.tango-controls.org/static/PyTango/latest/doc/html/index.html)


Download the latest version of NXS Configuration Server from

> [NXS Configuration Server](https://github.com/jkotan/nexdatas.configserver)

and extract the sources.

One can also download the lastest version directly from the git repository by
```
git clone https://github.com/jkotan/nexdatas.configserver/
```

Next, run the installation script
```
$ python setup.py install
```

### Technical details ###
  * [Details](https://github.com/jkotan/nexdatas/wiki/configserver)
    * [Introduction](https://github.com/jkotan/nexdatas/wiki/configserver)
    * [Client code](https://github.com/jkotan/nexdatas/wiki/configserver#client-code)

## Nexus Tools ##


### Introduction ###

Nexus Tools provides fast access to Configuration Server and Data Writer from command-line interface

### nxsdata ###

The nxsdata program is a command-line interface to Nexus Data Tango Server.
Program allows one to store NeXuS Data in H5 files.
The writer provides storing data from other Tango devices, various databases
as well as passed by a user client via JSON strings.

### nxsconfig ###

The nxsconfig program
is a command-line interface to NXS Configuration Tango Server.
It allows one to read XML configuration datasources
and components. It also gives possibility to
perform the process of component merging.

### nxscreate ###

The nxscreate program allows one to create simple datasources and components.


### Installation from sources ###

Install the dependencies:

> [PyTango](http://www.tango-controls.org/static/PyTango/latest/doc/html/index.html)


Download the latest version of Nexus Tools from

> [Nexus Tools](https://github.com/jkotan/nexdatas.tools)

and extract the sources.

One can also download the lastest version directly from the git repository by
```
git clone https://github.com/jkotan/nexdatas.tools/
```

Next, run the installation script
```
$ python setup.py install
```


## Install Debian packages ##

Debian Wheezy packages can be found in the HDRI repository.

To install the debian packages, add the PGP repository key
```
$ sudo su
$ wget -q -O - http://repos.pni-hdri.de/debian_repo.pub.gpg | apt-key add -
```
and then download the corresponding source list
```
$ cd /etc/apt/sources.list.d 
$ wget http://repos.pni-hdri.de/wheezy-pni-hdri.list
```
Finally,
```
$ apt-get update
$ apt-get install python-nxswriter python-nxsconfigserver nxsconfigtool nxstools 
```
and
```
$ apt-get install python-nxsrecselector nxselector
```
for component selector.

