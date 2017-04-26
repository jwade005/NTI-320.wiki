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

![](https://lh3.googleusercontent.com/mF7cXUKNrHWfPE0mfzGI1fREswY8u6UpohFBwd3zf61ZjYq5-bnKuuXWHPsMIEGOqyK1DVLmL0qEmCA8LwQEF0MopqVeJBZb2pXifX-xsSPxtaX8po9LF9aXDE1lN25lRf8LS1I_Fghqn8B6q5r6tD9kSLGHMVMIRdYru1tqrneBIquFFTwwsSXmv5AmY_nwcbzjOKi0Yv-uEEMw39yRAlUxm28cOkePDwUrEJaBYEv0lOi3C00CwM9Nr62LTK-9UB_buVC1jEEevGp5JDd-Db3pITNbRzMpyW3X96klE7kr5EpZ6MsKWbOHJG-YLnvbO6qRJFbfvhOSrWkIP_Xua7gByk1WFckTHeWExTZnBelLxzgRBYnZfvLriW-2JY05vsf4Y4k7jJQq4XO5_UIl1tXMWCV6WjIlFKnV-xoScYaQSLZdxU3F1Uv6p529bNHWR5kXs2SaaOGIEX4xFsE75uU_5ZCJpVyQn0apSDcMO0H24KIQw2zKWvxKTe7RQaUm9j1JvrM2WyGOSXQHJMNsm8q-OP9qx1sDsSRlsIVG3iTBaiDrYEHmpONvZo9fi-eIjVVExVNFOLRpzR5HxUgkIkQ7iOG6MQ9o4nXjOJkLIYJRUjWFDdA=w1306-h810-no)

# SMS Alert from Nagios

![](https://lh3.googleusercontent.com/RhXEUwZDEowlmo9WFdj0X7PSt0CeXShFH-74y7jbx019vjXwsUzVDvf99OY_olX9DniTk_90atJe7GB6_HJOxcn8Y5c7sTqO2tsqDo7ZCGmMgyhzzyFcDmnYUwDJGvCA54nGo8NE9mYj_lyAmeWy0fulzJZsPRsXUcVLxycD70-IO2XtTIGsOyMB74D6Hz-cxlwkY8dt1GVnaS2VekvryGjp2ls63217ky3SMa69mz8_Ct9h_VhuVstazP8T0t-fzJaCS1Jp8eMtIdQuo-hV1v7s06Ka5VDJ3bBE2sO8LuhskpL_pTO12MFt8zc_Ifbr1KDK_vZzLUycJwOoOkMbTDo6MqXdWHt9-Ge7WHglRYvfOVhi0R4uxd28kzSdOUxBfyW2hipFPPp5OHJIvcOVvHr3kR3tg3pgyGVy4Ir5IOS9fb-QuZswzKioZ8a446tGxDY0kbDEO6C7DhaNSZ562zmdCCzi8lifN46oxliaqaNDLqgm69stTjS6aZS3csFuRvfIw0dIwKTS9BT2oGQVbIOCkr9gmgBDJBADquLOHoUJKCqvSN0kH73r57TTPUBc0m-YX-diA7TrrbkVAr4WJFl8rd5VpDj-aBPIyuOKQRqXxjc=w920-h1634-no)