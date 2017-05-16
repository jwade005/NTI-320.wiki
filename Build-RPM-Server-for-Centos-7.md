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

    Save and Close the file.

Using ‘yumdownloader‘ (installed with yum-utils) command we can easily download rpm package along with its dependencies, as its name suggest it will not install the package but only downloads. In other words we can say yumdownloader is a utility for downloading RPMs from yum repositories.

    # yumdownloader <package_name>

    # yumdownloader --source <package_name>  # will download the source package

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


## Sample .SPEC file in planning phase >>> 

### This section of the spec file is called the "header."
    Name:           beta_spec
    Version:        1.0.0
    Release:        1%{?dist}
    Summary:        Wannabe SPEC file
    License:        GPL
    URL:            http://github.com/jwade005
    Vendor:         Jonathan
    Source0:        tar.gz	---> tar ball of the source code from the SOURCES directory or a URL 

    Requires:	---> defines the dependencies of the package after installation 
    BuildRequires:	---> defines the dependencies to build the package  

    %description -- the description section usually contains description about the package.

### This section of the spec file is where all the work is done by rpm.
    Preamble -- The preamble section contains information about the package being built and define any dependencies to 
                the package. In general, the preamble consists of entries, one per line, that start with a tag followed by 
                a colon, and then some information.

    %prep -- In this section, we prepare the software for building process. 
             Any previous builds are removed during this process and the source file(.tar) file is expanded, etc.
For the nrpe rpm package we are not using the Preamble or %prep sections in our spec files.

    %setup -- which removes any previous builds, untar the source files and changes the ownership of the files. 
    	      You can also use sh scripts under %prep section to perform this action but %setup macro simplifies the 
	      process by using predefined sh scripts.
%setup grabs the tar file from SOURCES and untars it in the BUILD directory. This is also where code is compiled if necessary. `%setup -q`

    %build -- This is the section that is responsible for performing the build. Usually the %build section is an sh script.
This is where binaries are compiled, if necessary. This step takes place in the BUILDROOT directory.

    %install -- the %install section is also executed as sh script just like %prep and %build. This is the step that is 
                used for the installation.
This step also takes place in the BUILDROOT directory. Sets up the chroot environment and copies files to the environment.
### The CHROOT environment:

Chroot is an operation that changes the apparent root directory for the current running process and their children. A program that is run in such a modified environment cannot access files and commands outside that environmental directory tree. This modified environment is called a chroot jail. -- Change root - ArchWiki -https://wiki.archlinux.org/index.php/change_root

***** The RPM is packaged here *****

    %files -- This section contains the list of files that are part of the package. If the files are not part of the 
              %files section then it wont be available in the package. Complete paths are required and you can set 
              the attributes and ownership of the files in this section.
This section lists all the files in the RPM and where they will be installed on the client system.

    %clean -- This section instructs the RPM to clean up any files that are not part of the application’s normal build 
              area. Lets say for an example, If the application creates a temporary directory structure in /tmp/ as part 
              of its build, it will not be removed. By adding a sh script in %clean section, the directory can be 
              removed after the build process is completed.

## Use the following command to build the rpm package:

`rpm build -bb <package_name> <dir_or_file_to_be_packaged>`

## After building the package, the directory structure will look like the following:

![](https://lh3.googleusercontent.com/hHqklmW3B-RPPvYY3wTGC5Og2MLduP4CBvZaj-kZqg1xk8QmSjBV2uGUs0HEi5jrRgNWgnWRS41ez-RBjt3NrP5bPQxKTUP3HS8B2DiGMm09sQuD8Wz87DxcKqgtR1sx4PoRvJbILqswBDhVyaFdvYj6LAb34__nr_tRvO2S_lRg60YOIcqjh5QGRpFksc0jdy_JyIJLLS0-PUuD_weQBEArXzcrpGrR8AXPMQU1HjuGuIE1oTjEE54U-zfStYwCxPUmYEcuYSz7l6HNHKqF6UQ87PPwHFF3chRsXwSKbC50-ZGLsthVznUsjwyNWcBrebL3oNZKPUpGsl6BhicCj9aLe5A0iDg4AXlfH0QUjtORCSdXqLWBARFL5uX50XXj0oza9aYptO2dnxJxbEfedzRnk1D-FQxrzAbpTNQcM2BgwGlnNoyw1xQp5DNiBE9K-qLyCIVRIZIWwU8W9T7idRS3ZtyW1iLojXhkZdFTBb5DPxaMPyVBA2pcigEBffzKAMuiTrNzfouBFqptBazEx09F-z_M07Aag40PVhG1LwoyPL9YXa2eG1IpNIKLfLsruFL9TBLfSqu2YJwpsyXrEgTxAamlxUVJW5YR0nVIZApj1jhEKp51MyEZzW5DdkT92YVPSsEZh3MU1U90mC9kDv2TVlzIqJztB5VUC2ML=w1070-h1118-no)

## To install the package, use the following command:

`sudo yum localinstall /path/to/dir/<package_name>`

![](https://lh3.googleusercontent.com/3vM8Zhq7j0SRjdjev8ISt9yNo5ZziXX77CMmNClcFllKgdY3BD5a1178zP_JoVwiX2QQIPOaQiNaVOm9hEdrJINJXx3FAKDF1nm7D56Un5JwDr48jRI5sb6ZmAzH8lORetJj-nCwhjhckVXT6qw1i95fh0wO-TCvIA1LBie6ydSA8gQMdgxl1IEeqs7ugNewyXC7fm516yOQkgeyP1P_Pe_a3yzg8la5mb4C07kiR7Oed9p9fMsPvSAOHwK4OJhWL-wWep4zMbmYVWEwmqpnNrof0U8SBwMcZEUpwoj0OV3e4pFIsNk0_E1ugm00zdMEka-unGU69yIrwqirE5as5OKqSKBF1aujpu9yraFDQVuAFWGjg2IrE8BYxse8aCg6OrrrrxDSEmZ3S1wkkv8r1t_HFkpD2rywkxGxXg4RMPZz3yLn9nRzbfAc9q_gg_vwSZdRgJASYmcHjiGYxskaRFHOL0p0xpjyJt5kgjAJbT9fhnYcXBX6NTSnFOPbt5_PDVBDAb6lYEhRJT5nByTmUysmBXVWOMN7zoG71j5Og4pwInmZDt55oBguJhz6IVX01a1fD-DnSc2wGfdWMv-HUXiDTVvKySvBSbnWj3xk4IM6DA96nddsgXidbytx4ii-QmpUbik9ahFf2AuPBjC27XqNz7D8JI1PxG0ixKFK=w1700-h1286-no)

## Directory structure after package installation:

![](https://lh3.googleusercontent.com/CWMDeUyZuLbxdwvkKcldTMTGFWWfZfHPEV6jnrWpq0qyzfLNweYXACzSOqwTe2rZ1yjIXiZFRuPONlXs2ePpzzNXTmVz6shh3gXIUh9xAU3nGAMqq32raX0h357onAo4TGgIe9rsnvWczj4LIoHPYjUeEcmSVrxZdS428ZbwcFrU9Is7wX_p-_FSjeJI_vl22C5kUxVMG9akF-J_n65zAlS6fmNEOIYIWZ_RKrsUEqEaAWCEg1j8bX4ilOn66eUuPeHb6c9Bs47ObhQrk5dubFTh-tOCJO1tBIpuLxTCOEJvFewssX6hQmx5b0YYg7hbKWguO-dsXx9jgbZ65RxXCS1DwBvnS_QAQLFmu8xFNQxjtdNhVhmgApzXQVjzvwqsGBGcVdhrJv_irNPqAzB__zR-H9SJmEyE38yN8pKcnEI93eFnQjPVrkf5G1InpWVRZeSFzsh89jUuDLvGwrN83qK1DnDv2zuIxqa5Nfxfdb__0eW84TSJUN0UUsOYZ87GeMsQr0aJ0M7kF_Wu64-D-UN91IBhXWYDPoCwt72nDZuigmb4uEkb3LdffCknneiHPdkn8U-0LaANaMLQ_hB-yw147145ohn7Ib1fjFv_M7X2FcVS_M_F1mlhTw_9iGrhcoyk663Z0ofyYWNx0xPtFdigwqfxA9yiH-s-vuOg=w986-h362-no)