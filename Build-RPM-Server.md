![](http://phpwazo.com/wp-content/uploads/2016/02/RPM_Package.jpg)
# Build RPM Server for Centos 7

## It's a best practice to use an underprivileged user and sudo for the stuff that requires privilege.
## You NEVER, ever, ever, ever want to build RPM packages as root. Doing so may damage your system. `[insert sad face]`

    [Jonathan@rpm-a ~]$ history
        1  sudo su
        2  sudo yum -y install redhat-rpm-config
        3  mkdir -p ~/rpmbuild/{BUILD,RPMS,SOURCES,SPECS,SRPMS}
        4  echo '%_topdir %(echo $HOME)/rpmbuild' > ~/.rpmmacros
        5  sudo yum install make
        6  sudo yum -y install yum-utils
        7  vim /etc/yum.repos.d/srpm.repo
        8  sudo vim /etc/yum.repos.d/srpm.repo
        9  history


    [Jonathan@rpm-a ~]$ cd rpmbuild
    [Jonathan@rpm-a rpmbuild]$ ls -l -all
    total 4
    drwxrwxr-x. 7 Jonathan Jonathan   67 Apr 28 17:09 .
    drwx------. 4 Jonathan Jonathan 4096 Apr 28 17:14 ..
    drwxrwxr-x. 2 Jonathan Jonathan    6 Apr 28 17:09 BUILD
    drwxrwxr-x. 2 Jonathan Jonathan    6 Apr 28 17:09 RPMS
    drwxrwxr-x. 2 Jonathan Jonathan    6 Apr 28 17:09 SOURCES
    drwxrwxr-x. 2 Jonathan Jonathan    6 Apr 28 17:09 SPECS
    drwxrwxr-x. 2 Jonathan Jonathan    6 Apr 28 17:09 SRPMS
    [Jonathan@rpm-a rpmbuild]$ 
