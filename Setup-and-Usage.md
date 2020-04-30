# Installation

### Getting Started

First, visit [the Releases page](https://github.com/MTACS/ThemeKit/releases) to get the latest version of ThemeKit.


#### Before Running ThemeKit (Important):

First you must disable SIP. This is required since we are temporarily modifying system files and in order to have access to their asset metadata we must unlock SIP or macOS complains. *Re-enabling SIP will mess up your setup and themes so you should revert any theme changes before re-enabling!*

If you are on Catalina (10.15+) you must run `sudo mount -uw /` after disabling SIP and rebooting.

Next run:

```
chmod -R 757 /System/Applications/
chmod -R 757 /Applications/
```

You are now ready to run ThemeKit and start applying themes!

# Adding Themes

There are not a lot of themes available currently but you can convert your own iOS themes to ThemeKit themes with  [zTheme](https://github.com/JosephShenton/zTheme). 

The [ThemeKit Website](https://themekit.io) currently does not have a lot on it but will soon have a store and system where you can download, host, and redistribute your themes easily. ThemeKit has a special URI scheme which allows you to install themes directly from the browser. If you are hosting your own theme the schema URI is:

```
themekit://open/https://<URL TO BUNDLE>.zip
```

If users have ThemeKit installed, clicking this will automatically open ThemeKit up and download it for them!