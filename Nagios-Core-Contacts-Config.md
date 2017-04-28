## `/etc/nagios/objects/contacts.cfg`

    ###############################################################################
    # CONTACTS.CFG - SAMPLE CONTACT/CONTACTGROUP DEFINITIONS
    #
    #
    # NOTES: This config file provides you with some example contact and contact
    #        group definitions that you can reference in host and service
    #        definitions.
    #
    #        You don't need to keep these definitions in a separate file from your
    #        other object definitions.  This has been done just to make things
    #        easier to understand.
    #
    ###############################################################################



    ###############################################################################
    ###############################################################################
    #
    # CONTACTS
    #
    ###############################################################################
    ###############################################################################

    # Just one contact defined by default - the Nagios admin (that's you)
    # This contact definition inherits a lot of default values from the 'generic-contact'
    # template which is defined elsewhere.

    define contact{
        contact_name                    nagiosadmin			; Short name of user
        use				    generic-contact			; Inherit default values from generic-contact template (defined above)
        alias                           Jonathan Admin			; Full name of user
        email                           *****@gmail.com	; <<***** CHANGE THIS TO YOUR EMAIL ADDRESS ******
        pager                           ***-***-****
	    service_notification_period             24x7
        service_notification_options            w,u,c,r,f,s
        service_notification_commands           notify-service-by-email,notify-service-by-pager
        host_notification_period                24x7
        host_notification_options               d,u,r,f,s
        host_notification_commands              notify-host-by-email,notify-service-by-pager
        }

    define contact{
        contact_name                    cactiadmin                      ; Short name of user
        use                             generic-contact                 ; Inherit default values from generic-contact template (defined above)
        alias                           Cacti Admin	                ; Full name of user
        email                           *****@seattlecentral.edu
        pager                           ***-***-****
        service_notification_period             24x7
        service_notification_options            w,u,c,r,f,s
        service_notification_commands           notify-service-by-email,notify-service-by-pager
        host_notification_period                workhours
        host_notification_options               d,u,r,f,s
        host_notification_commands              notify-host-by-email,notify-service-by-pager
        }

    define contact{
        contact_name                    centosadmin                      ; Short name of user
        use                             generic-contact                 ; Inherit default values from generic-contact template (defined above)
        alias                           Centos Admin                     ; Full name of user
        email                           *****@icloud.com       ; <<***** CHANGE THIS TO YOUR EMAIL ADDRESS ******
        pager                           ***-***-****
        service_notification_period             24x7
        service_notification_options            w,u,c,r,f,s
        service_notification_commands           notify-service-by-email,notify-service-by-pager
        host_notification_period                workhours
        host_notification_options               d,u,r,f,s
        host_notification_commands              notify-host-by-email,notify-service-by-pager
        }


    define contact {
	contact_name                    high_priority           		; Short name of user
        use	                        generic-contact         	; Inherit default values from generic-contact template (defined above)
        alias                           highpriority             	; Full name of user
        email                           *******@sms.att.net         	; <<***** CHANGE THIS TO YOUR EMAIL ADDRESS ******
        pager                           ***-***-****
	      service_notification_period             24x7
        service_notification_options            w,u,c,r,f,s
        service_notification_commands           notify-service-by-email,notify-service-by-pager
        host_notification_period                24x7
        host_notification_options               d,u,r,f,s
        host_notification_commands              notify-host-by-email,notify-service-by-pager
        }

    define contact{
        contact_name                    medium_priority           	; Short name of user
        use                             generic-contact         	; Inherit default values from generic-contact template (defined above)
        alias                           mediumpriority            	; Full name of user
        email                           *****@seattlecentral.edu	; <<***** CHANGE THIS TO YOUR EMAIL ADDRESS ******
	      service_notification_period             24x7
        service_notification_options            w,u,c,r,f,s
        service_notification_commands           notify-service-by-email
        host_notification_period                workhours
        host_notification_options               d,u,r,f,s
        host_notification_commands              notify-host-by-email
        }

    define contact{
        contact_name                    low_priority           		; Short name of user
        use                             generic-contact         	; Inherit default values from generic-contact template (defined above)
        alias                           lowpriority            		; Full name of user
        email                           *****@icloud.com		; <<***** CHANGE THIS TO YOUR EMAIL ADDRESS ******
	      service_notification_period             24x7
        service_notification_options            w,u,c,r,f,s
        service_notification_commands           notify-service-by-email
        host_notification_period                workhours
        host_notification_options               d,u,r,f,s
        host_notification_commands              notify-host-by-email
   	}


    ###############################################################################
    ###############################################################################
    #
    # CONTACT GROUPS
    #
    ###############################################################################
    ###############################################################################

    # We only have one contact in this simple configuration file, so there is
    # no need to create more than one contact group.

    define contactgroup{
        contactgroup_name       admins
        alias                   Nagios Administrators
        members                 nagiosadmin
        }

    define contactgroup{
        contactgroup_name       highpriority
        alias                   high
        members                 high_priority
        }

    define contactgroup{
        contactgroup_name       mediumpriority
        alias                   medium
        members                 medium_priority
        }

    define contactgroup{
	     contactgroup_name	     lowpriority
	     alias	             low
	     members		     low_priority
	}

# `/etc/nagios/conf.d/cacti-a.cfg`

    # Define a host for the cacti-a machine

    define host{
        use                     linux-server            ; Name of host template to use
                                                        ; This host definition will inherit all variables that are defined
                                                        ; in (or inherited by) the linux-server host template definition.
        host_name               cacti-a
        alias                   cacti-a
        address                 10.138.0.4
	contacts		cactiadmin,high_priority,medium_priority,low_priority
        }

    ###############################################################################
    ###############################################################################
    #
    # SERVICE DEFINITIONS
    #
    ###############################################################################
    ###############################################################################

    # Define a service to "ping" the cacti-a machine

    define service{
        use                             generic-service         ; Name of service template to use
        host_name                       cacti-a
        service_description             PING
        check_command                   check_ping!100.0,20%!500.0,60%
	      contact_groups			admins,highpriority,mediumpriority,lowpriority
	      contacts               		cactiadmin,high_priority,medium_priority,low_priority
        }

    # Define a service to check HTTP on the cacti-a machine.
    # Disable notifications for this service by default, as not all users may have HTTP enabled.

    define service{
        use                             generic-service         ; Name of service template to use
        host_name                       cacti-a
        service_description             HTTP
        check_command                   check_http
        notifications_enabled           0
	contact_groups	      		admins,highpriority
        contacts	                cactiadmin,high_priority
        }

    # Define a service to check the disk space of the root partition
    # on the cacti-a machine.  Warning if < 20% free, critical if
    # < 10% free space on partition.

    define service{
        use                             generic-service         ; Name of service template to use
        host_name                       cacti-a
        service_description             Root Partition
        check_command			check_nrpe!check_disk!20%!10%!/
     	contact_groups			admins,mediumpriority
        contacts			cactiadmin,medium_priority

	}

    # Define a service to check the number of currently logged in
    # users on the cacti-a machine.  Warning if > 20 users, critical
    # if > 50 users.

    define service{
        use                             generic-service         ; Name of service template to use
        host_name                       cacti-a
        service_description             Current Users
        check_command			check_nrpe!check_users!20!50
        contact_groups			lowpriority
	contacts	      		low_priority
	}


    # Define a service to check the number of currently running processes
    # on the cacti-a machine.  Warning if > 250 processes, critical if
    # > 400 processes.

    define service{
        use                             generic-service         ; Name of service template to use
        host_name                       cacti-a
        service_description             Total Processes
        check_command			check_nrpe!check_procs!250!400!RSZDT
        contact_groups			mediumpriority
	contacts			medium_priority
	}

    # Define a service to check the load on the cacti-a machine.

    define service{
        use                             generic-service         ; Name of service template to use
        host_name                       cacti-a
        service_description             Current Load
        check_command			check_nrpe!check_load!5.0,4.0,3.0!10.0,6.0,4.0
        contact_groups			mediumpriority
	contacts			medium_priority
	}

    # Define a service to check SSH on the cacti-a machine.
    # Disable notifications for this service by default, as not all users may have SSH enabled.

    define service{
        use                             generic-service         ; Name of service template to use
        host_name                       cacti-a
        service_description             SSH
        check_command			check_ssh
        notifications_enabled		0
        contact_groups			lowpriority
	contacts			low_priority
	}

    # define service to check memory usage

    define service{
        use                            generic-service
        host_name                      cacti-a
        service_description            Check RAM
        check_command                  check_nrpe!check_mem
	contact_groups		       admins,highpriority,mediumpriority
	contacts		       cactiadmin,high_priority, medium_priority
	}


# `/etc/nagios/conf.d/test-1-nti320.cfg`

    # Define a host for the test-1-nti320 machine

    define host{
        use                     linux-server            ; Name of host template to use
                                                        ; This host definition will inherit all variables that are defined
                                                        ; in (or inherited by) the linux-server host template definition.
        host_name               test-1
        alias                   test-1-nti320
        address                 10.138.0.3
	contacts		centosadmin,high_priority,medium_priority,low_priority
        }

    ###############################################################################
    ###############################################################################
    #
    # SERVICE DEFINITIONS
    #
    ###############################################################################
    ###############################################################################

    # Define a service to "ping" the test-1-nti320 machine

    define service{
        use                             generic-service         ; Name of service template to use
        host_name                       test-1
        service_description             PING
        check_command                   check_ping!100.0,20%!500.0,60%
	contact_groups			admins,highpriority,mediumpriority,lowpriority
	contacts               		centosadmin,high_priority,medium_priority,low_priority
	}

    # Define a service to check HTTP on the test-1-nti-320 machine.
    # Disable notifications for this service by default, as not all users may have HTTP enabled.

    define service{
        use                             generic-service         ; Name of service template to use
        host_name                       test-1
        service_description             HTTP
        check_command                   check_http
	contact_groups			admins,highpriority
        contacts	                centosadmin,high_priority
	}

    # Define a service to check the disk space of the root partition
    # on the test-1-nti-320 machine.  Warning if < 20% free, critical if
    # < 10% free space on partition.

    define service{
        use                             generic-service         ; Name of service template to use
        host_name                       test-1
        service_description             Root Partition
        check_command			check_nrpe!check_disk!20%!10%!/
	contact_groups			admins,mediumpriority
        contacts			centosadmin,medium_priority
	}


    # Define a service to check the number of currently logged in
    # users on the test-1-nti-320 machine.  Warning if > 20 users, critical
    # if > 50 users.

    define service{
        use                             generic-service         ; Name of service template to use
        host_name                       test-1
        service_description             Current Users
        check_command			check_nrpe!check_users!20!50
        contact_groups			lowpriority
	contacts			low_priority
	}


    # Define a service to check the number of currently running processes
    # on the test-1-nti-320 machine.  Warning if > 250 processes, critical if
    # > 400 processes.

    define service{
        use                             generic-service         ; Name of service template to use
        host_name                       test-1
        service_description             Total Processes
        check_command			check_nrpe!check_procs!250!400!RSZDT
        contact_groups			mediumpriority
	contacts			medium_priority
	}


    # Define a service to check the load on the test-1-nti-320 machine.

    define service{
        use                             generic-service         ; Name of service template to use
        host_name                       test-1
        service_description             Current Load
        check_command			check_nrpe!check_load!5.0,4.0,3.0!10.0,6.0,4.0
        contact_groups			mediumpriority
	contacts			medium_priority
	}


    # Define a service to check SSH on the test-1-nti-320 machine.
    # Disable notifications for this service by default, as not all users may have SSH enabled.

    define service{
        use                             generic-service         ; Name of service template to use
        host_name                       test-1
        service_description             SSH
        check_command			check_ssh
        notifications_enabled		0
        contact_groups			lowpriority
	contacts			low_priority
	}

    # define service to check memory usage

    define service{
        use                            generic-service
        host_name                      test-1
        service_description            Check RAM
        check_command                  check_nrpe!check_mem
	contact_groups		       admins,highpriority,mediumpriority
	contacts		       centosadmin,high_priority, medium_priority
	}

# Email Alert from Nagios

![](https://lh3.googleusercontent.com/ZrLxsQzvuSCZ4JQBHfNcv6EkTDXwHRx5ke7NYqtgr7_RImRQXu1ptoT5DcS1jMt3mOfcTBIvb2DSGnIkEfhvLrrUOTCZhwQGnj5oGN9G_YLnzs1PDeO3x5iNQCKQTp4PEnhpSvdKzf5-AlIBmo6Rez7ji_AGG_Hla0au6mYNXOPGWa-bkiJvnLs04u4hCTR4ZWi9_i02LF_oE9_GLF07y18Tbps5WH0FtO5JtoDy6VEkDYDSiBXO1ewF3czmdqiOLT7ajve7BKQYF3ST_zg0WmH30XhugoSWN4k94mw9AvUOKQ9T9rWZ1Dd3t8ZNESUFtU7sNFdZowBSSHv6izWdoiW9zbXsMRNilJReJoqsRi29rntQLnbjEzaYzfvIZCLnn2A5AyMkjfEfaG8GGiQHv0WuxA8dgSWDwYtJDgShTTYaKVKG-WHkqnlTt9NcSHXsLvZpPs4nxTXHRqzn7ge2_UWDC8Vu156tL6A1pFxaUrij0lYm0OHINfcyVfceM-CgPSAq1qav-Ik-D6g9hzI5zilINf1oYX_Db894KhIkjyQknQrpuElPSANNwYXxohy65os8OGv_UVWxF1_Cdbyz8JSXhE9hMVTzejlvEog-6SIZSHY9_wY8JUpwWrHbtM8ad4ljfvEqIT-4njdEAguS7VTX7AKRyanxTZPU6xTW=w1306-h810-no)


# SMS Alert from Nagios

![](https://lh3.googleusercontent.com/D-oYIVPiZYyft-ZkkfS3d4BqIKHuMT4gYmBYijswYioQpiTiBIgfyc18TxepBvDTXmYGpifJzWa32_TlKRH-GGkJSLuArjU9M8qcK7VD-Mo3I9lITjTIdLpeP67Wvi9bXIgGM_Gsa9l9ueeHmuTM7KuEbvK1B3R5vMuDMMfTcJKKsIGJ9QiNqHe1_YROtPTBdZZWvpyK-tnRSqwmMWnULzl77stK5sCYXKRZz3tIQdg__Zvu-FGaaJKdP0o-phIkBhm-jY2m0a4Zk846Eu06RCZ9DKtc5IlnE2BEBoD7bukHL0I5H7cTfTfcBBJQxl9ULY3hedPYXGZIbfgfv3W59PBNSx8ZZWTYFz7fIiOZcYFDE8VYYFkYd_d-MyoDbDWe0TYcOvUw95BKJfontH7v4RLGGEwDRLQdHgWe-qkqUlI-1d0VU1X61oApx_Q3-gFI1wboEuGt6qZpjvsmyaiNWCr3wu07cUmRE407AAK5gQ82CZ6Y1w0nsiML5d0FTOptC2ls4QkWAHoJJ4qiV7z9wZ4aatfuSZU0GCYcVEizgsiBS8fV-DNnCKXpVTKAB1DQIAtkBJk_NIrXDCZ8XrWW9S37mZtNV9BK5_-Oo34B2WrojOAo4b2lJRzuuoHMTecG2svbjwqgTu_8PcdyXKy4_DI0cMKcrHxXq1iAxWlK=w920-h1634-no)