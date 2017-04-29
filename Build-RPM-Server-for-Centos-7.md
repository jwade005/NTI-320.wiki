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
        7  sudo vim /etc/yum.repos.d/CentOS-Sources.repo and enable the repos for access to source packages

    # CentOS-Sources.repo
    #
    # The mirror system uses the connecting IP address of the client and the
    # update status of each mirror to pick mirrors that are updated to and
    # geographically close to the client.  You should use this for CentOS updates
    # unless you are manually picking other mirrors.
    #
    # If the mirrorlist= does not work for you, as a fall back you can try the 
    # remarked out baseurl= line instead.
    #
    #

    [base-source]
    name=CentOS-$releasever - Base Sources
    baseurl=http://vault.centos.org/centos/$releasever/os/Source/
    gpgcheck=1
    enabled=1     <----HERE change from 0 to 1
    gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

    #released updates 
    [updates-source]
    name=CentOS-$releasever - Updates Sources
    baseurl=http://vault.centos.org/centos/$releasever/updates/Source/
    gpgcheck=1
    enabled=1     <----HERE change from 0 to 1
    gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

    #additional packages that may be useful
    [extras-source]
    name=CentOS-$releasever - Extras Sources
    baseurl=http://vault.centos.org/centos/$releasever/extras/Source/
    gpgcheck=1
    enabled=1     <----HERE change from 0 to 1
    gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

    #additional packages that extend functionality of existing packages
    [centosplus-source]
    name=CentOS-$releasever - Plus Sources
    baseurl=http://vault.centos.org/centos/$releasever/centosplus/Source/
    gpgcheck=1
    enabled=1     <----HERE change from 0 to 1
    gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

    [rhel-src]
    name=Red Hat Enterprise Linux $releasever - $basearch - Source
    baseurl=ftp://ftp.redhat.com/pub/redhat/linux/enterprise/$releasever/en/os/SRPMS/
    enabled=1     <----HERE change from 0 to 1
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

# SPEC Files

The SPEC file contains instructions on how to build RPM, what files are part of package and where it should be installed.

The spec file usually consists of the following different sections:

    * Preamble – The preamble section contains information about the package being built and define any dependencies to the package. In general, the preamble consists of entries, one per line, that start with a tag followed by a colon, and then some information.
    * %prep – In this section, we prepare the software for building process. Any previous builds are removed during this process and the source file(.tar) file is expanded, etc.
    * %setup which removes any previous builds, untar the source files and changes the ownership of the files. You can also use sh scripts under %prep section to perform this action but %setup macro simplifies the process by using predefined sh scripts.
    * %description – the description section usually contains description about the package.
    * %build – This is the section that is responsible for performing the build. Usually the %build section is an sh script.
    * %install – the % install section is also executed as sh script just like %prep and %build. This is the step that is used for the installation.
    * %files – This section contains the list of files that are part of the package. If the files are not part of the %files section then it wont be available in the package. Complete paths are required and you can set the attributes and ownership of the files in this section.
    * %clean – This section instructs the RPM to clean up any files that are not part of the application’s normal build area. Lets say for an example, If the application creates a temporary directory structure in /tmp/ as part of its build, it will not be removed. By adding a sh script in %clean section, the directory can be removed after the build process is completed.


## Sample .SPEC file in planning phase >>> NFS: Client mount command (fstab), could r/w a file as well

    # cat /Jonathan/rpmbuild/SPECS/check_nfs.spec
    Name:           check_nfs
    Version:        1.0.0
    Release:        1
    Summary:        Nagios plugin to check NFS service and make sure it is functioning properly.
    Group:          Applications/Monitoring
    License:        GPL
    URL:            http://www.github.com/jwade005
    Vendor:         jwade005 NTI320 SCC
    Source:         http://github.com/nagios/plugins/check_nrpe/%{name}-%{version}.tar.gz
    Prefix:         %{_prefix}
    Packager: 	Jonathan
    BuildRoot:      %{_tmppath}/%{name}-root

    %description
    Simple and easy to use local and remote (with check_nrpe) plugin to check the NFS service to make sure it is functioning properly.

    %prep
    %setup -q -n %{name}-%{version}

    %build
    CFLAGS="$RPM_OPT_FLAGS" ./configure --prefix=%{_prefix} --mandir=%{_mandir} --sysconfdir=/usr/lib64/nagios/plugins/

    make

    %install
    [ "$RPM_BUILD_ROOT" != "/" ] && rm -rf $RPM_BUILD_ROOT

    make DESTDIR=$RPM_BUILD_ROOT install
    rm -rf $RPM_BUILD_ROOT%{_datadir}/doc/%{name}

    %clean
    [ "$RPM_BUILD_ROOT" != "/" ] && rm -rf $RPM_BUILD_ROOT

    %files
    %defattr(-,root,root)
    %doc README AUTHORS SCRIPT CONFIG ChangeLog
    %doc /usr/lib64/nagios/plugins/*.sh
    %doc /usr/lib64/nagios/plugins/*.txt
    %{_bindir}/usr/lib64/nagios/plugins/

    %changelog

    In this file, under % prep section you may noticed the macro “%setup -q -n %{name}-%{version}”. This macro executes the following command in the background.

    cd /usr/lib64/nagios/plugins/
    rm -rf check_nfs
    gzip -dc /usr/lib64/nagios/plugins/check_nfs-1.0.0.tar.gz | tar -xvvf -
    if [ $? -ne 0 ]; then
       exit $?
    fi
    cd /usr/lib64/nagios/plugins/
    chown -R nagios.nagios check_nfs
    chmod +x check_nfs