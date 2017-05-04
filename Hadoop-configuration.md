1. dependencies
    1.1 JDK, JDK 1.8 resolved "OutOfMemoryError PermGen space", we will use this version then.
2. creating a local yum repository
    This section explains how to set up a local yum repository to install CDH on the machines in your cluster. There are a number of reasons you might want to do this, for example:

The machines in your cluster do not have Internet access. You can still use yum to do an installation on those machines by creating a local yum repository.
You may want to keep a stable local repository to ensure that any new installations (or re-installations on existing cluster members) use exactly the same bits.
Using a local repository may be the most efficient way to distribute the software to the cluster members.
To set up your own internal mirror, follow the steps below. You need an Internet connection for the steps that require you to download packages and create the repository itself. You also need an Internet connection to download updated RPMs to your local repository.

Download the repo file. Click the link for your RHEL or CentOS system in the table, find the appropriate repo file, and save in /etc/yum.repos.d/.

