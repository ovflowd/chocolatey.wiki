Translating **Chocolatey** help the community.

Importing HabboWEB Language File
--------------------------------

First at all you need import the HabboWEB jSON Language Package. You can check if **Chocolatey** already have it by accessing the following folder: `resources\views\habbo-web-l10n`, if doesn't exists, grab it getting the file from your Local Habbo Community. 

The Base URL is `https://images.habbo.com/habbo-web-l10n/` you just need add your country code on the end.
Like `https://images.habbo.com/habbo-web-l10n/de.json`, `DE` means Deutschland.

If your country doesn't have a Local Habbo Community, I recommend grabbing the `com.blade.php` from the languages folder of Chocolatey and edit manually. 

**Observation.:** Be carefully if you edit it. There are _template engine_ variables that need be carefully remained.

If you grabbed the file from your Local Community, download it and saves it at `countrycode.blade.php` and put in the languages folder `resources\views\habbo-web-l10n`.

You will need apply the language template engine variables on the respective places. This require `intermediate` php skills. But if you want you can remain the language file untouched. You choose.

**Observation.:** we truly recommend the second option, editing the base `com.blade.php`.

Translating Chocolatey Pages
----------------------------

The next step it's translate the `views` (pages) from Chocolatey.

You need go to the folder `resources/lang`, check if your country code folder exists. If yes, maybe it's actually translated. 

![](https://image.prntscr.com/image/UF1eQXx8TEGX_fRy5uCEIw.png)

You just need edit file by file, editing the template languages.

![](https://image.prntscr.com/image/zZ1RoQG9RRuhjhq4tWozYQ.png)

After editing all files you're done.

**Observation.::** Currently Chocolatey doesn't support translation of some images on the HabboWEB Pages that have specific images for each country, like the F.A.Q's. In the future we will update Chocolatey to allow that.

Testing Language
----------------

Test the edited Language by editing on `config/chocolatey.php` the Language.

<pre>
    /*
    |--------------------------------------------------------------------------
    | Server Language
    |--------------------------------------------------------------------------
    |
    | Hotel Language Setting
    | Available Actually: com, br
    |
    */

    'siteLanguage' => 'com',

    /*
    |--------------------------------------------------------------------------
    | Server Country
    |--------------------------------------------------------------------------
    |
    | Hotel Country Settings
    |
    */

    'location' => [
        'country'   => 'us',
        'continent' => 'na',
    ],
</pre>

Just change the country code and siteLanguage things.

**And you're all set.**