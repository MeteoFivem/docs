---
description: >-
  How to install the Meteo V2 package on Windows for GTA V Legacy or Enhanced, using our txAdmin recipe or the manual download.
icon: download
metaLinks:
  alternates:
    - servers/meteo-fivem-server/documentation/installation-guide.md
---

# Installation Guide

Meteo package installation is the easiest installation you can find. We have optimized this as best as we can. If you have any questions, open a ticket on our <a href="https://discord.meteofivem.net" target="_blank">Discord</a>.

***

## Pick Your Game Version

The package works on both versions of GTA V. Each one has its own recipe and its own manual download, so pick one now and use the same one in every step below.

| | GTA V Legacy | GTA V Enhanced |
| --- | --- | --- |
| txAdmin recipe | `recipe.yaml` | `recipe-enhanced.yaml` |
| Manual download | `meteo-v2-package-legacy.zip` | `meteo-v2-package-enhanced.zip` |
| Prompt Studio maps | Supported | Not supported yet |

{% hint style="warning" %}
**Want to use the Prompt Studio maps?** Pick **Legacy**. The Prompt Studio maps don't support Enhanced yet.
{% endhint %}

{% hint style="info" %}
If you don't need the Prompt Studio maps, both versions get the same package. Pick the game version your server runs on.
{% endhint %}

***

## Setting Up

{% stepper %}
{% step %}
**VS Code and WinRAR**

First set up <a href="https://code.visualstudio.com/" target="_blank">VS Code</a>. Also <a href="https://www.rarlab.com/download.htm" target="_blank">WinRAR</a> if you need it
{% endstep %}

{% step %}
**HeidiSQL with MariaDB**

Set up <a href="https://mariadb.org/download" target="_blank">MariaDB</a> and <a href="https://www.heidisql.com/download.php" target="_blank">HeidiSQL</a>. Make sure to set no password
{% endstep %}

{% step %}
**FiveM artifacts**

Download the FiveM artifacts for the game version you picked. They are different for Legacy and Enhanced

* **GTA V Legacy:** <a href="https://docs.fivem.net/docs/server-download/?platform=legacy&os=windows&branch=latest" target="_blank">Legacy artifacts</a>
* **GTA V Enhanced:** <a href="https://docs.fivem.net/docs/server-download/?platform=enhanced&os=windows" target="_blank">Enhanced artifacts</a>

{% hint style="info" %}
Enhanced servers also need the <a href="https://aka.ms/vs/17/release/vc_redist.x64.exe" target="_blank">Microsoft Visual C++ Redistributable</a> installed
{% endhint %}
{% endstep %}
{% endstepper %}

***

## Install the Package

There are 2 ways to install. Pick one of the tabs below.

{% tabs %}
{% tab title="Option 1 - txAdmin Recipe" %}
{% hint style="info" %}
txAdmin downloads everything and sets up the database for you. If the recipe fails, use the manual download
{% endhint %}

{% stepper %}
{% step %}
**Create your server folder**

Create a new folder with the name you want. This is where your files will be. Inside it create a folder called `fivem-data` and put the artifacts there. This keeps the artifacts organized and easy to update when there is a FiveM artifact update
{% endstep %}

{% step %}
**Open FXServer**

Now find `FXServer.exe` inside `fivem-data` and open it. Run the txAdmin setup process as usual
{% endstep %}

{% step %}
**Deployment type**

On the deployment type select **Remote URL Template**

<figure><img src="../../.gitbook/assets/meteo_install_remote_url.webp" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Paste our recipe**

Paste the recipe for the game version you picked and click **Next**

**GTA V Legacy**

```
https://raw.githubusercontent.com/MeteoStudios/meteo-v2-recipe/main/recipe.yaml
```

**GTA V Enhanced**

```
https://raw.githubusercontent.com/MeteoStudios/meteo-v2-recipe/main/recipe-enhanced.yaml
```

{% hint style="warning" %}
Only paste one. If you pick the wrong one, delete the server folder and start this part again with the right one
{% endhint %}

<figure><img src="../../.gitbook/assets/meteo_install_recipe_url.webp" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Data location**

Keep the suggested path and click **Save**

<figure><img src="../../.gitbook/assets/meteo_install_data_location.webp" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Recipe deployer**

Click **Go to Recipe Deployer**

<figure><img src="../../.gitbook/assets/meteo_install_recipe_deployer.webp" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Review recipe**

Click **Next**

<figure><img src="../../.gitbook/assets/meteo_install_review_recipe.webp" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**License key**

Get the license key from <a href="https://portal.cfx.re/servers/registration-keys" target="_blank">here</a>, paste it and click **Run Recipe**

{% hint style="warning" %}
Make sure this is the CFX account you used when you made the purchase. Otherwise it will not work
{% endhint %}

<figure><img src="../../.gitbook/assets/meteo_install_registration_key.webp" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Wait**

Wait for it to download the recipe

<figure><img src="../../.gitbook/assets/meteo_install_run_recipe.webp" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Done**

Once it says done click **Next**

<figure><img src="../../.gitbook/assets/meteo_install_recipe_done.webp" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Do not start the server yet**

Don't click **Save & Run Server** yet. Keep this page open

<figure><img src="../../.gitbook/assets/meteo_install_save_and_run.webp" alt=""><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}

First part is successfully done now :) Lets go to the [Meteo Scripts](#meteo-scripts) part.
{% endtab %}

{% tab title="Option 2 - Manual Download" %}
{% hint style="info" %}
Same package as the recipe, you just download it and run the SQL files yourself
{% endhint %}

{% stepper %}
{% step %}
**Create your server folder**

Create a new folder with your brand name or anything you want. This is where your files will be
{% endstep %}

{% step %}
**Download the package**

Download the zip for the game version you picked and unzip it into your folder. You will get the `server-data` and `database` folders

* **GTA V Legacy:** <a href="https://github.com/MeteoStudios/meteo-v2-recipe/releases/latest/download/meteo-v2-package-legacy.zip" target="_blank">meteo-v2-package-legacy.zip</a>
* **GTA V Enhanced:** <a href="https://github.com/MeteoStudios/meteo-v2-recipe/releases/latest/download/meteo-v2-package-enhanced.zip" target="_blank">meteo-v2-package-enhanced.zip</a>

{% hint style="info" %}
Both zips have the same files. The only difference is the `server.cfg` inside, which is already set up for that game version
{% endhint %}
{% endstep %}

{% step %}
**License key**

Get the license key from <a href="https://portal.cfx.re/servers/registration-keys" target="_blank">here</a>. Open `server-data\server.cfg` and put it in place of `ENTER_YOUR_LICENSE_KEY`

```
sv_licenseKey "your_license_key"
```

{% hint style="warning" %}
Make sure this is the CFX account you used when you made the purchase. Otherwise it will not work
{% endhint %}
{% endstep %}

{% step %}
**Run the SQL files**

Open the `database` folder. Click on the SQL file, open it using HeidiSQL and run it. Do it in this order

1. `meteov2.sql`
2. `meteov2data.sql`

{% hint style="danger" %}
You must run `meteov2.sql` first. It creates the `meteov2` database and the tables. Don't run `meteov2data.sql` first or it will fail
{% endhint %}
{% endstep %}

{% step %}
**FiveM Data**

Download the FiveM artifacts for the game version you picked if you haven't already

* **GTA V Legacy:** <a href="https://docs.fivem.net/docs/server-download/?platform=legacy&os=windows&branch=latest" target="_blank">Legacy artifacts</a>
* **GTA V Enhanced:** <a href="https://docs.fivem.net/docs/server-download/?platform=enhanced&os=windows" target="_blank">Enhanced artifacts</a>

Inside your folder create a folder called `fivem-data` and put the artifacts there. This keeps the artifacts organized and easy to update when there is a FiveM artifact update
{% endstep %}

{% step %}
**Open FXServer**

Now find `FXServer.exe` inside `fivem-data` and open it. Run the txAdmin setup process as usual
{% endstep %}

{% step %}
**Deployment type**

On the deployment type select **Existing Server Data**

<figure><img src="../../.gitbook/assets/meteo_install_existing_data.webp" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Server data folder**

Copy the path to your `server-data` folder, paste it and click **Next**. It will find the `server.cfg`, click **Save**

<figure><img src="../../.gitbook/assets/meteo_install_server_cfg.webp" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Do not start the server yet**

Don't start the server yet. Lets add the scripts first
{% endstep %}
{% endstepper %}

First part is successfully done now :) Lets go to the [Meteo Scripts](#meteo-scripts) part.
{% endtab %}
{% endtabs %}

***

## Meteo Scripts

{% stepper %}
{% step %}
**Download the scripts**

Go to the CFX portal and download **Meteo Studios Scripts Bundle** from <a href="https://portal.cfx.re/assets/granted-assets?page=1&sort=asset.updated_at&direction=asc&search=Meteo+Studios+Scripts+Bundle" target="_blank">here</a>
{% endstep %}

{% step %}
**Unzip to resources**

Open your `resources` folder, open the downloaded zip and unzip it there

{% hint style="warning" %}
Make sure you end up with `resources\[meteostudios]` and not a folder inside another folder
{% endhint %}

<figure><img src="../../.gitbook/assets/meteo_install_resources_folder.webp" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Start the server**

Now go back to txAdmin and start the server. If you used the recipe click **Save & Run Server**
{% endstep %}
{% endstepper %}

That part is done.

***

## Prompt Studio Maps

{% hint style="info" %}
This part is optional. Skip it if you are not using Prompt Studio maps
{% endhint %}

{% hint style="danger" %}
**GTA V Legacy only.** The Prompt Studio maps don't support Enhanced yet. If your server runs on Enhanced, skip this part. You can still set up your own maps with the in-game creators below
{% endhint %}

If you would like to use Prompt Studio maps, follow the guide below. Default locations are configured for these maps. Thanks to Prompt Studio for supporting us and collaborating with us. You can get the Prompt Studio maps for our package from <a href="https://store.prompt-mods.com/store/package/7718215" target="_blank">here</a>.

{% hint style="info" %}
You can set up the package for any maps you want using our <a href="https://docs.meteostudios.net/packages/meteo-v2-package/in-game-creators" target="_blank">in-game creators</a>, without having to change any code.
{% endhint %}

{% stepper %}
{% step %}
**Download the maps**

Download these from the CFX portal

* Prompt's - Meteo V2 (Part 1)
* Prompt's - Meteo V2 (Part 2)
* Prompt's - Meteo V2 (Part 3)
{% endstep %}

{% step %}
**Unzip to prompt-maps**

Unzip everything and put it in the `resources\[assets]\[prompt-maps]` folder. Make sure to put them in the right folder
{% endstep %}

{% step %}
**Check the map data**

Start the server and check the console. Make sure it shows **Mapdata is the same as maps installed** like this

<figure><img src="../../.gitbook/assets/meteo_install_mapdata_ok.webp" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Join**

That's it, now you can join :)
{% endstep %}
{% endstepper %}

***

For more configurations please refer to the configuration guide.

{% content-ref url="configuration-guide.md" %}
[Configuration Guide](configuration-guide.md)
{% endcontent-ref %}

{% hint style="success" %}
**Need help?** Open a ticket on our official Discord at <a href="https://discord.meteofivem.net" target="_blank">discord.meteofivem.net</a>. Our team is there to help every customer.
{% endhint %}
