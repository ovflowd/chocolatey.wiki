The **CORS** Feature it's really important. You define who can consume the **Chocolatey API** and some **Pages**

To have a `100% working Chocolatey Scenario` we recommend configure the `cors` flag in the `config/chocolatey.php` file. You can set a list of allowed addresses and IP's.

**Warning.:** don't forget to add the domain where **Chocolatey** run's in the **Cors** List.