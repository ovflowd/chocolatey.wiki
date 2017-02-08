Putting **Chocolatey** into Maintenance Mode, is quite simple.

You have _two_ ways of doing it.

### Putting Chocolatey Engine on Maintenance

This isn't the recommended method, but will turn only the `API` in Maintenance Mode, Website will be still accessible. 

You only need configure the `forceMaintenance` flag from `config/chocolatey.php` into `true`

### Putting the Entire Environment on Maintenance

You can also make the Entire CMS on Maintenance, redirecting to the Maintenance Page.

You only need open your **Terminal/CMD** and write `php artisan down`

To put back online, you need only write `php artisan up`

#### Custom Twitter

The second method also allow custom Twitter Widget Configuration, see the **Twitter** configuration on 
`config/chocolatey.php` on the flag `twitter`.