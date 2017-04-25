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

### * restart postfix

    systemctl restart postfix

### * send test email

    echo "Test mail from postfix" | mail -s "Test Postfix" <your_email_address>@gmail.com

### * check the log for error messages:

    tail /var/log/maillog


# Configure nagios for email alerts and everything should be good to go! :)

