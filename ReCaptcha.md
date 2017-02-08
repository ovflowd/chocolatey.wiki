You can use **ReCaptcha** without problems in `localhost`, `127.0.0.1` and other development scenarios. But in domains **Google's Recaptcha** will ask for an `API Key` 

### Getting Recaptcha

You can easily get the Key by accessing this [page](https://www.google.com/recaptcha/intro/)

You only need click on **Get Recaptcha**.

You will need set a list of `white-listed` (allowed) domains. After submitting you will receive a KEY.

### Configuring Key

You need open `config/chocolatey.php` and find the `recaptcha` flag. Replace the value for the **Key** that you got from **Google's Recaptcha** Website.

**Now you're all set**