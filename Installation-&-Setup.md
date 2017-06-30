# **Flagship For WooCommerce** Installation Guide
### system requirements
- minimum:

> Requires PHP v5.3.2+ WordPress v4.4+ WooCommerce v2.5.5. For WooCommerce installation guide, please visit [woocommerce installation guide](https://docs.woothemes.com/document/installing-uninstalling-woocommerce/). 

- recommended:

> Works better with PHP v5.6.x+ WordPress v4.6.x+ WooCommerce v2.6.x+. 

### non-technical requirements
- Owning an activated **FlagShip Account** ([click here](https://smartship.flagshipcompany.com/company/register) to register for a new one)
- Having a **FlagShip Shipping API** access token. ([click here](https://auth.smartship.io/tokens/) to request an access token!)

## Before starting, make sure you have properly done all of the following steps:
- Owning a WordPress site with administrator control
- Having **WooCommerce** Plugin _installed, activated, and configured_
- Able to access (FTP) WordPress installation's plugin directories (If you are unaware of doing so, check this [youtube video](https://www.youtube.com/watch?v=WULIQioBnOE))

## Installation Guide
- Download flagship-for-woocommerce.zip zip archive;

> Download Latest Release [Here](https://github.com/flagshipcompany/flagship-for-woocommerce/releases/latest), or browse all [historical releases](https://github.com/flagshipcompany/flagship-for-woocommerce/releases).

- Unarchive the zip archive and upload the folder `flagship-for-woocomerce` to `/wp-content/plugins/`

> ![image](https://cloud.githubusercontent.com/assets/5373898/13267492/8964cfc6-da4b-11e5-9104-6f2b668861fd.png)

- Log in as admin on your WordPress website. Go to the dashboard. Then, go to plugins page (on left hand side navigation submenu).

> ![image](https://cloud.githubusercontent.com/assets/5373898/13267802/243b6414-da4d-11e5-9fc6-ed6ae38f0e06.png)

- Click activate link under the title FlagShip WooCommerce Shipping

> Ignore any notification or warning and click settings link under the title FlagShip WooCommerce Shipping

This is how the global settings of the plugin looks like:

> ![screen shot 2017-06-30 at 11 34 45 am](https://user-images.githubusercontent.com/8826928/27742885-40f2e14e-5d88-11e7-8698-4e8b704a07b7.png)

- Enable flagShip shipping by checking the checbox `Enable this shipping method`
- Take some time to fill all of the settings. (Access Token is absolutely required. Otherwise, You won't be able to get discounted rate nor being able to print the shipping labels.)

> For WooCommerce v2.6.x or newer, you *must* additionally fill settings per each of shipping zones that had "FlagShip Shipping" as shipping method.

> To configure the settings per shipping zone, go through WooCommerce Settings > Shipping > Shipping Zones and click on each of the link entitled by "FlagShip Shipping". You may customize your settings per shipping zones. i.e. different FlagShip Shipping settings for different shipping zones. 

> As of v1.0.5, sooner as if FlagShip Shipping were added to the target shipping zone, all global settings will be copied into that target shipping zone.

**Lacking of shipping settings** per shipping zone may cause plugin to throw API warning such as

> ```FlagShip API Error:
Missing `x-smartship-token` header or could not find a valid token or your company is banned or disabled. Flagship Shipping has some difficulty in retrieving the rates. Please contact site administrator for assistance.```

This is how the shipping zones page might look like:

> ![capture all flagship shipping 100116](https://cloud.githubusercontent.com/assets/5373898/19041682/fa13c97e-8956-11e6-8907-df3f6728c1d1.png)

This is how it might look like your own shipping zones' settings:

> ![screen shot 2017-06-30 at 11 38 47 am](https://user-images.githubusercontent.com/8826928/27743057-c4699702-5d88-11e7-8a24-d02044c5110e.png)

- Don't forget to save the settings by clicking on `Save changes` button on the bottom of the page.