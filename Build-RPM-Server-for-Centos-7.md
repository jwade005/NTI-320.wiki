![](http://phpwazo.com/wp-content/uploads/2016/02/RPM_Package.jpg)![](https://www.wps.com/images/wps4linux/linux.png)![](https://encrypted-tbn2.gstatic.com/images?q=tbn:ANd9GcTx_Ag7POoEfgMX3iORxzdR2_6014mW-VWcOPW8T2ylzjRURrLRTA)
## It's a best practice to use an underprivileged user and sudo for the stuff that requires privilege.
### You NEVER, ever, ever, ever want to build RPM packages as root. Doing so may damage your system. `[insert sad face]`

    [Jonathan@rpm-a ~]$ history
    # Install the RPM-Build package and the macros and helper scripts package:
        1  sudo yum -y install rpm-build
        2  sudo yum -y install redhat-rpm-config
     # To create the RPM building environment, run the two commands below:
        3  mkdir -p ~/rpmbuild/{BUILD,RPMS,SOURCES,SPECS,SRPMS}
        4  echo '%_topdir %(echo $HOME)/rpmbuild' > ~/.rpmmacros
    # Install extra packages with some useful tools and stuff:
        5  sudo yum -y install make
        6  sudo yum -y install yum-utils # This Package includes utilities that make yum easier and more powerful to use!
    # Create the following file and add some code to it
        7  sudo vim /etc/yum.repos.d/srpm.repo

    [rhel-src]
    name=Red Hat Enterprise Linux $releasever - $basearch - Source
    baseurl=ftp://ftp.redhat.com/pub/redhat/linux/enterprise/$releasever/en/os/SRPMS/
    enabled=1
    gpgcheck=1
    gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release

    Save and Close the file.

Using ‘yumdownloader‘ command we can easily download rpm package along with its dependencies, as its name suggest it will not install the package but only downloads. In other words we can say yumdownloader is a utility for downloading RPMs from yum repositories.

    # yumdownloader <package_name>

–destdir option in yumdownloader command is used to specify the path of directory where we want to save the downloaded rpms.
–resolve option in yumdownloader will resolve the dependency and will download the required packages.

    Example: # yumdownloader <package_name> --destdir /path/to/directory --resolve

From now on, whenever you use 'yum' to download packages, it will attempt to download source files. 
To disable this, use the following command:

    sudo yum -y install <package name> --disablerepo=rhel-src

## Ready to downloa source code and build some packages!!! 

Directory Structure after RPM-Build install:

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

Make sure you build the RPM server with lots of disk space. Minimum 50GB.

    [Jonathan@rpm-a ~]$ df -h
    Filesystem      Size  Used Avail Use% Mounted on
    /dev/sda1        50G  1.6G   49G   4% /
    
After the installs, there will be around 49G available.