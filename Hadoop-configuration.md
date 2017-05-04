1. dependencies
    1.1 JDK, JDK 1.8 resolved "OutOfMemoryError PermGen space", we will use this version then.
    1.2 carefully chose the version of hadoop, hive, spark, hue, sqoop, zookeeper, hbase, solr etc., so that it all can work together without any conflicts.

2. creating a local yum repository
   if you are working on the environments where it can not connect to internet, It's better to create a local yum repository, Even maven repository if needed. because there will be lot of dependencies when you try to install/complies packages etc.,
   referring the link here for details: [https://www.cloudera.com/documentation/enterprise/5-9-x/topics/cdh_ig_yumrepo_local_create.html](https://www.cloudera.com/documentation/enterprise/5-9-x/topics/cdh_ig_yumrepo_local_create.html) 
3. create user/group hdpadm/hadoop, 
4. setup ssh pass-wordless connection for each of host/node for user hdpadm.
5. change host-name chszhdp00x, add entry in the /etc/sysconfig/network. run command "hostname chszhdp00x" to get it valid immediately 
6. untar/unzip hadoop package and move it to /opt
7. change ownship of /opt, chown -R hdpadm:hadoop /opt