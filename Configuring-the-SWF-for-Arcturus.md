This little tutorial shows how Configuring the SWF for Arcturus + Chocolatey.

# Finding where you will host the SWF
You can host the SWF locally, or in a web host. Actually there exists many free hosts. But I will recommend you a Cheap Host, that I'd use, It's really cheap and it's unlimited. (unlimitedwebhosting.co.uk)

If you use a web host for hosting your SWF, you just need upload the SWF.

# Downloading the SWF Pack
Actually you can use any (Any SWF Pack that comes with Production Files) _SWF Pack_ with Arcturus, what you really need it's Arcturus Habbo.swf

First at all we will download a sample SWF Pack from RetroRipper, [here](https://retroripper.com/uploads/plusemu/PlusEMU-SWF-23-2-2017.rar).

# Hosting your SWF
Decided where to host? So let's host it.

## Hosting it locally
You can host it along with Chocolatey, you just need extract everything inside the `/public/` directory from Chocolatey. We recommend you creating a subfolder for the SWF, like `/public/swf/`

**Observation.:** When you configure the SWF links, remember! The BASE URI will be `http://mysite.com/public/swf_folder_name/`.

## Hosting it on the WEB
It's easy, just extract the .RAR file, and upload the files over the web.

**Recommendation.:** Extract the files and create a ZIP file. Uploading an unique ZIP files it's faster than upload hundred of individual files.

# Patching Arcturus Habbo.swf
Arcturus Actually uses `PRODUCTION-201601012205-226667486` of Habbo Hotel.

You can download the SWF by clicking [here](http://arcturus.wf/mirrors/PRODUCTION-201611291003-338511768.swf).

After downloading it, rename the `PRODUCTION-201611291003-338511768.swf` to `Habbo.swf`.

You need copy the file inside the folder that it's inside the `/gordon/` folder of the SWF.

# Configuring External Variables.
This part it's REALLY important.

You need change all SWF links that are on the SWF (whatever they are like) to your actual SWF URL. (That means that you need change the BASE URI from all SWF URI's of the External Variables).

This part can be little hard. We recommend if you have any question creating a Thread on Habbo Hotel Help Section, by clicking [here](http://forum.ragezone.com/f333/).

# Configuring Chocolatey Configuration Files
Now you need open `config/chocolatey.php` and change all related thing of SWF. You need configure all URI's to your SWF URI's.

Remember that each SWF has a different folder/naming structure. Be sure that the gamedata configuration are exactly than from this folder: `/public/your-swf/gamedata`.

# Testing SWF
This section it's hard. But necessary.

Test your SWF by entering on Hotel. And voila.

**Observation.:** Be sure that also Emulator IP and Emulator Port are configured correctly.
