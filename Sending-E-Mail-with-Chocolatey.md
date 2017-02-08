**Chocolatey** it's one of the uniques CMS's that have full functional:

* Password Recovery
* Account Confirmation
* Change E-Mail Address

You can easily got those Feature Working.

### Testing the Mail Service

You can configure a local **test scenario** for delivering mails. You just need download [FakeSMTP](http://nilhcem.com/FakeSMTP/download.html).

You will need [Java JRE](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)

# Installing Mail Server

## Locally Mail Servers

You can use local mail servers to work to deliver your e-mails.

### On Windows

I recommend this [Simple Free SMTP Server](https://www.softstack.com/freesmtp.html)

It's really easy and simple to use. Only to deliver e-mails.

### On Linux

I recommend **Postfix**

#### For Ubuntu

Click [here](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-postfix-on-ubuntu-16-04) to go to the tutorial.

#### For CentOS

Click [here](http://tecadmin.net/install-and-configure-postfix-on-centos-redhat/) to go to the tutorial.

## Not Locally

**Laravel** allows using many Cloud based Mail Services to deliver your e-mails, check it out [here](https://laravel.com/docs/master/mail)

# Configuring Mail Service on Chocolatey

You need configure both `.env` and `config/chocolatey.php` mail sections in order to have successfully mail delivering.