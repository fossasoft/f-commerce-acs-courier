<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset=".github/assets/loop-dark-still.webp">
    <source media="(prefers-reduced-motion: reduce)" srcset=".github/assets/loop-light-still.webp">
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/loop-dark.webp">
    <img src=".github/assets/loop-light.webp" alt="Looping 3D animation: parcels ride a conveyor and get a label" width="480">
  </picture>
</p>

<h1 align="center">ACS Courier for f-commerce</h1>

<p align="center">Make ACS vouchers from your orders, print the labels and hand the driver the list of the day.</p>

<p align="center">
  <a href="https://github.com/fossasoft/f-commerce-acs-courier/releases/latest"><img src="https://img.shields.io/github/v/release/fossasoft/f-commerce-acs-courier?style=flat-square&label=release&color=171717&labelColor=52525b" alt="Latest release"></a>
  <a href="https://f-commerce.io"><img src="https://img.shields.io/badge/f--commerce-2.8.0%20or%20newer-171717?style=flat-square&labelColor=52525b" alt="f-commerce: 2.8.0 or newer"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/licence-GPL--3.0-171717?style=flat-square&labelColor=52525b" alt="licence: GPL-3.0"></a>
</p>

<p align="center">
  <a href="https://f-commerce.io">f-commerce.io</a> ·
  <a href="https://docs.f-commerce.io/extensions">Documentation</a> ·
  <a href="https://github.com/fossasoft/f-commerce-acs-courier/releases/latest">Download</a> ·
  <a href="https://github.com/fossasoft/f-commerce-acs-courier/issues">Report a problem</a> ·
  <a href="https://fossasoft.com">Fossasoft</a>
</p>

```sh
php fc package github https://github.com/fossasoft/f-commerce-acs-courier
php fc extension install other acs_courier
```

## What it does

| | |
|---|---|
| **From the order** | An ACS Courier tab with the address, weight and cash on delivery filled in. One press creates the voucher. |
| **Labels** | Thermal or A4, one at a time or many together, from the first free label on the sheet |
| **Pickup lists** | Issue, show and print the list of the day |
| **Tell the customer** | Change the order status and email the tracking number |
| **Without an order** | Vouchers for anything else you send |
| **Test and live** | Both sets of credentials side by side |
| **Languages** | English and Greek |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/settings-dark.webp">
    <img src=".github/assets/settings-light.webp" alt="The settings page of ACS Courier in the f-commerce admin" width="760">
  </picture>
</p>

## How it works

1. Open an order and choose the **ACS Courier** tab.
2. Check the details and press **Create voucher**. ACS answers with the voucher number.
3. Print the label. The customer gets the tracking number, if you ticked it.
4. At the end of the day issue the pickup list and give it to the driver.

## What you need

- f-commerce 2.8.0 or newer
- The ACS web service credentials: company ID and password, user ID and password, API key and billing code. ACS gives them to its business customers. Ask for test credentials too.
- A shipping method for the checkout. This extension does not add one: use a built-in method and [shipping rules](https://docs.f-commerce.io/extensions).

## Install

**In the admin**

1. Open **Extensions > Installer > Add from GitHub** and paste:

   ```text
   https://github.com/fossasoft/f-commerce-acs-courier
   ```

2. Open **Extensions > Extensions > Other**, press **Install** beside ACS Courier and then **Edit** (the pencil).

**Over SSH**, in the shop's folder, run the commands at the top of this page.

**From a file:** download `acs_courier.fcmod.zip` from the [latest release](https://github.com/fossasoft/f-commerce-acs-courier/releases/latest) and upload it in **Extensions > Installer**. Keep the file name: it is the extension's code.

## Set up

1. Leave **Environment** on Test, fill in the test credentials, turn **Status** on and save.
2. Open an order, choose the **ACS Courier** tab and press **Create voucher**. Print the label and check it. Test vouchers do not change the order or email the customer.
3. Choose Live, fill in the live credentials and save. **Live vouchers are real, and ACS charges for them.**

| Setting | |
|---|---|
| Sender | The sender name on the voucher. Your shop's name at first. |
| Weight | For orders whose products have no weight. ACS takes 0.5 kg or more. |
| Weight from the products | On at first. Off: every order starts with the weight above |
| Size | Length, width and height in cm that a new voucher starts with. Empty at first |
| Customer's comment as notes | Puts what the customer wrote at the checkout in the delivery notes. Off at first |
| Label | The label of the "Print the label" link. The list offers both kinds. |
| Label without an order | The same, for shipments you make without an order |
| Paid on delivery | Payment methods that fill in cash on delivery with the order's total, in euro. Cash On Delivery is selected by default. |
| Order status, Email the customer | Filled in on the order page; you can change them for each voucher |

Saved passwords and the API key are never shown again. Leave them empty to keep them.

Other user groups need access to `extension/acs_courier/other/acs_courier` in System > Users > User Groups: "access" to see and print, "modify" to create. Changing the order status also needs "modify" on `sale/order`.

## Every day

1. Create and print the vouchers of the day's orders.
2. In the extension's **Pickup lists** tab, issue the list, print it and give it to the driver.

When ACS sends its Excel file with the cash on delivery it paid out, choose it in the **Cash on delivery paid out** tab. The shop reads the voucher numbers in the second column, shows their orders and changes their status together, without emailing the customers. Your browser reads the file; only the numbers go to the shop.

Good to know:

- When ACS gives no clear answer (a timeout, for example), the voucher shows as **Not confirmed**. Look for it at ACS before you make another one.
- The bin takes a voucher off the shop's list only. **Cancel it at ACS yourself.**
- Labels are not stored in the shop. Each print asks ACS for the PDF.
- ACS puts up to 10 labels in one file. For more, the shop opens one tab for each 10, so allow pop-ups. Printing many together follows the ACS documentation and has not been tried with a real account yet.
- Live requests are kept 4 seconds apart, so issuing many vouchers takes a while.
- The weight is the sum of the products' weights, without weights added by options.
- More than one parcel on a voucher has not been tried with ACS. Test it first, and check that every parcel gets a label.

## Update

**Extensions > Installer > Check** looks for a new release here, then press **Update**. Your settings stay. To update by itself, turn on **Automatic updates** for the package and schedule this from the shop's folder:

```sh
php fc package auto-update
```

## Remove

Press **Uninstall** beside ACS Courier in Manage extensions > Other first, then in Extensions > Installer. Its settings are deleted. The table with your vouchers (`acs_voucher`, after your table prefix) stays.

## For developers

`./build.sh` writes the zip and its checksum to `dist/`. Raise the version in `package/install.json` for each release and attach both files to it.

<details>
<summary>What is where, and how to develop without ACS</summary>

```text
package/                          what goes in the zip
  install.json, icon.png
  system/library/acs_client.php   the ACS web service, without anything of the shop
  admin/controller/other/         settings, vouchers, pickup lists
  admin/controller/event/         adds the tab to the order page: no core file is changed
  admin/model/other/              the voucher table
  admin/language/, admin/view/
tests/stub.php                    stands in for ACS
acs-logo.png                      original ACS media kit logo
```

Run the stand-in:

```sh
ACS_STUB_LOG=/tmp/acs.log php -S 127.0.0.1:9099 tests/stub.php
```

Then add this to `admin/config.php` of a development shop:

```php
define('ACS_COURIER_URL', 'http://127.0.0.1:9099/');
```

In the settings use company ID `demo`, company password `p&ss"word`, API key `stub-key` and anything for the rest. Recipient names `FAIL 500`, `FAIL ROW` and `FAIL HTML` make it fail. Never leave that line in a live shop: vouchers would not reach ACS.

</details>

How extensions are made: [docs.f-commerce.io/extensions](https://docs.f-commerce.io/extensions).

## More for your shop

| | |
|---|---|
| Payments | [Piraeus Bank](https://github.com/fossasoft/f-commerce-piraeus-bank) · [myPOS](https://github.com/fossasoft/f-commerce-mypos) |
| Couriers | [ELTA Courier](https://github.com/fossasoft/f-commerce-elta-courier) |
| Marketplaces and feeds | [Skroutz](https://github.com/fossasoft/f-commerce-skroutz) · [BestPrice](https://github.com/fossasoft/f-commerce-bestprice) · [Product Feeds](https://github.com/fossasoft/f-commerce-product-feeds) |
| Analytics and ads | [Google Analytics and Ads](https://github.com/fossasoft/f-commerce-google) · [Meta Pixel](https://github.com/fossasoft/f-commerce-meta) · [TikTok Pixel](https://github.com/fossasoft/f-commerce-tiktok) |
| Search | [Smart Search](https://github.com/fossasoft/f-commerce-smart-search) |
| Alerts | [Telegram Alerts](https://github.com/fossasoft/f-commerce-telegram) |
| Languages | [Greek language pack](https://github.com/fossasoft/f-commerce-greek) |

The extensions that come with the shop are in the [catalog](https://f-commerce.io/marketplace).

## Licence

[GNU GPL version 3](LICENSE.md). Excel files are read with [SheetJS](https://sheetjs.com) (`admin/view/javascript/xlsx.core.min.js`, Apache License 2.0). This extension is made by Fossasoft. ACS did not make it and does not support it. The ACS logo comes from the [official media kit](https://www.acscourier.net/en/useful-info/about-acs/acs-media-kit/).

---

<p align="center">
  Made by <a href="https://fossasoft.com">Fossasoft</a> for <a href="https://f-commerce.io">f-commerce</a>, the free, open source shop you host yourself.<br>
  <a href="https://github.com/fossasoft/f-commerce">Source code</a> · <a href="https://docs.f-commerce.io">Documentation</a> · <a href="https://demo.f-commerce.io">Live demo</a> · <a href="https://discord.gg/4hR8AMYH6">Discord</a>
</p>
