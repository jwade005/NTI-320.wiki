## relay email from nagios to gmail account

### * edit `/etc/postfix/main.cf` to include the following lines:

    relayhost = [smtp.gmail.com]:587
    smtp_use_tls=yes
    smtp_sasl_auth_enable = yes
    smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
    smtp_sasl_security_options = noanonymous
    smtp_sasl_mechanism_filter = plain
    smtp_tls_CAfile = /etc/ssl/certs/ca-bundle.crt

### * turn on 2-step authentication in gmail

Google requires that 2-step authentication be active in order to use the "app password" feature.

### * request an "app password" from google: 

`https://support.google.com/accounts/answer/185833`

### * create `/etc/postfix/sasl_passwd` file with the following contents:

    [smtp.gmail.com]:587    <your_email_address@gmail.com>:<unique_app_pass_from_google>

### * add it to the postfix configuration

    postmap /etc/postfix/sasl_passwd


### * edit the /etc/postfix/master.cf file with this change:

Change

    smtp      inet  n       -       n       -       -       smtpd

To

    587      inet  n       -       n       -       -       smtpd

### * add sasl packages to Centos 7

    yum -y install cyrus-sasl cyrus-sasl-plain

### * Make sure you are using postfix and not sendmail. Easiest way to get rid of sendmail: `yum -y remove sendmail`

### * restart postfix

    systemctl restart postfix

### * change `admin_email` on line 1181 of `nagios.cfg` to match your gmail address

### * in the `/etc/nagios/objects/commands.cfg` file, add `/usr/bin/mail -r $ADMINEMAIL$ -s` the "-r $ADMINEMAIL$" into the notify-by-email commands after `/usr/bin/mail` and before `-s`

### * send test email

    echo "Test mail from postfix" | mail -s "Test Postfix" <your_email_address>@gmail.com

### * check the log for error messages:

    tail /var/log/maillog


# Configure nagios for email alerts and everything should be good to go! :)

# Email Alert from Nagios

![](https://lh3.googleusercontent.com/ZrLxsQzvuSCZ4JQBHfNcv6EkTDXwHRx5ke7NYqtgr7_RImRQXu1ptoT5DcS1jMt3mOfcTBIvb2DSGnIkEfhvLrrUOTCZhwQGnj5oGN9G_YLnzs1PDeO3x5iNQCKQTp4PEnhpSvdKzf5-AlIBmo6Rez7ji_AGG_Hla0au6mYNXOPGWa-bkiJvnLs04u4hCTR4ZWi9_i02LF_oE9_GLF07y18Tbps5WH0FtO5JtoDy6VEkDYDSiBXO1ewF3czmdqiOLT7ajve7BKQYF3ST_zg0WmH30XhugoSWN4k94mw9AvUOKQ9T9rWZ1Dd3t8ZNESUFtU7sNFdZowBSSHv6izWdoiW9zbXsMRNilJReJoqsRi29rntQLnbjEzaYzfvIZCLnn2A5AyMkjfEfaG8GGiQHv0WuxA8dgSWDwYtJDgShTTYaKVKG-WHkqnlTt9NcSHXsLvZpPs4nxTXHRqzn7ge2_UWDC8Vu156tL6A1pFxaUrij0lYm0OHINfcyVfceM-CgPSAq1qav-Ik-D6g9hzI5zilINf1oYX_Db894KhIkjyQknQrpuElPSANNwYXxohy65os8OGv_UVWxF1_Cdbyz8JSXhE9hMVTzejlvEog-6SIZSHY9_wY8JUpwWrHbtM8ad4ljfvEqIT-4njdEAguS7VTX7AKRyanxTZPU6xTW=w1306-h810-no)

# SMS Alert from Nagios

![](https://lh3.googleusercontent.com/D-oYIVPiZYyft-ZkkfS3d4BqIKHuMT4gYmBYijswYioQpiTiBIgfyc18TxepBvDTXmYGpifJzWa32_TlKRH-GGkJSLuArjU9M8qcK7VD-Mo3I9lITjTIdLpeP67Wvi9bXIgGM_Gsa9l9ueeHmuTM7KuEbvK1B3R5vMuDMMfTcJKKsIGJ9QiNqHe1_YROtPTBdZZWvpyK-tnRSqwmMWnULzl77stK5sCYXKRZz3tIQdg__Zvu-FGaaJKdP0o-phIkBhm-jY2m0a4Zk846Eu06RCZ9DKtc5IlnE2BEBoD7bukHL0I5H7cTfTfcBBJQxl9ULY3hedPYXGZIbfgfv3W59PBNSx8ZZWTYFz7fIiOZcYFDE8VYYFkYd_d-MyoDbDWe0TYcOvUw95BKJfontH7v4RLGGEwDRLQdHgWe-qkqUlI-1d0VU1X61oApx_Q3-gFI1wboEuGt6qZpjvsmyaiNWCr3wu07cUmRE407AAK5gQ82CZ6Y1w0nsiML5d0FTOptC2ls4QkWAHoJJ4qiV7z9wZ4aatfuSZU0GCYcVEizgsiBS8fV-DNnCKXpVTKAB1DQIAtkBJk_NIrXDCZ8XrWW9S37mZtNV9BK5_-Oo34B2WrojOAo4b2lJRzuuoHMTecG2svbjwqgTu_8PcdyXKy4_DI0cMKcrHxXq1iAxWlK=w920-h1634-no)