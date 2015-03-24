# Project goals #

The aim of this project is to implement a Tango server that manages data IO for synchrotron (and maybe neutron) beamlines.
The server should satisfy the following requirements
  * remove responsibility for data IO from the beamline control client
  * provide a simple configuration mechanism via NXDL
  * read data from the following sources without client interaction
    * SQL databases (MySQL, Postgres, Oracle, DB2, ...)
    * other TANGO servers
    * JSON records (important for the interaction with the client and SARDANA)
  * the first implementation of the server will be written in Python
  * the communication model of the first implementation will be strictly synchronous (future version most probably will support other communication models too)
  * the control client software has full control over the behavior of the server via TANGO commands
  * only low data-rate sources will be handled directly by the server. High data-rate sources will write their data independently and additional software will add this data to the Nexus file produced by the server once the experiment is finished.

The server should make it easy to implement control clients which write Nexus files as the entire Nexus logic is kept in the server. Clients only produce NXDL configurations or use third party tools for this job.
The first Python implementation of this server will serve as a proof of concept.