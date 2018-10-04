**match_hash.sh** is the script that can compare an *.csv* containing hash values of processes and either keep the bad ones or remove the good ones. This script has been created to run on a *Debian 9* distribution.

It has been done to be standalone, which means that this script can run on its own and get all the software and packages it needs before running. Note that match_hash.sh requires:
- ElasticSearch 6.4.2

If the software is not already installed on your machine, it will automatically get the official *elasticsearch-6.4.2.deb* package and install it.
If ElasticSearch is not already started, it starts the programm.
