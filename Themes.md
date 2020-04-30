# Bundling a Theme

Each theme has a specific hierarchy to load into ThemeKit. 

**You will want to use MacOS for this, Windows is known to have some issues when creatings `.bundle`s.**

To create a theme, make a new folder and name it to your theme. Next, add `.bundle` to the folder name as an extension. This will create a .bundle "file" which is actually just a container for all of your icons.

Before we do that, we need a file called `Info.plist`. This will contain the name of the theme, it's version, your contact info and others. A template of this can be found below:

```xml
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>URL</key>
	<string>https://yourwebsite.com</string>
	<key>usesFeatures</key>
	<true/> <!--If this is set, ThemeKit will load 5 icons from your theme: Settings, Messages, Mail, Music (iTunes), Preview. Leave this off if your theme does not include those icons-->
	<key>BundleIdentifier</key>
	<string>com.you.yourtheme</string>
	<key>DisplayName</key>
	<string>Awesome Theme</string>
	<key>Author</key>
	<string>You</string>
	<key>Version</key>
	<string>1.0.0</string>
</dict>
</plist>
```

Each icon must have the bundle identifier of the app it is for. ThemeKit has a built in function to put all of these in a file, and can be found under Settings (⌘ + ,)

Below you can find a large list of system and common application bundle identifiers!

# Bundle Identifiers

* com.apple.SFSymbols
* com.apple.siri.launcher
* com.apple.Music
* com.apple.findmy
* com.apple.QuickTimePlayerX
* com.apple.Chess
* com.apple.PhotoBooth
* com.apple.iBooksX
* com.apple.Notes
* com.apple.Image_Capture
* com.apple.Home
* com.apple.Preview
* com.apple.news
* com.apple.TextEdit
* com.apple.podcasts
* com.apple.TV
* com.apple.stocks
* com.apple.mail
* com.apple.Dictionary
* com.apple.AddressBook
* com.apple.backup.launcher
* com.apple.FontBook
* com.apple.FaceTime
* com.apple.Maps
* com.apple.exposelauncher
* com.apple.Stickies
* com.apple.Photos
* com.apple.iChat
* com.apple.calculator
* com.apple.VoiceMemos
* com.apple.launchpad.launcher
* com.apple.reminders
* com.apple.AppStore
* com.apple.Automator
* com.apple.iCal
* com.apple.systempreferences
* com.apple.airport.airportutility
* com.apple.VoiceOverUtility
* com.apple.Terminal
* com.apple.ActivityMonitor
* com.apple.screenshot.launcher
* com.apple.grapher
* com.apple.audio.AudioMIDISetup
* com.apple.SystemProfiler
* com.apple.keychainaccess
* com.apple.MigrateAssistant
* com.apple.ScriptEditor2
* com.apple.ColorSyncUtility
* com.apple.Console
* com.apple.DiskUtility
* com.apple.BluetoothFileExchange
* com.apple.bootcampassistant
* com.apple.DigitalColorMeter
* com.apple.finder
* com.readdle.smartemail-Mac
* com.torusknot.SourceTreeNotMAS
* com.krill.CodeRunner
* com.google.Chrome
* codes.rambo.AirBuddy
* com.app.stocks
* com.microsoft.VSCode
* com.parallels.desktop.console
* com.yourcompany.unetbootin
* com.apple.dt.Xcode
* com.saurik.Impactor
* com.spotify.client
* com.apple.iMovieApp
* com.daisydiskapp.DaisyDisk
* com.apple.Safari
* com.lepidu.RecBoot
* com.ittybittyapps.Reveal2
* com.brave.Browser
* com.github.GitHubClient
* com.authy.authy-mac
* com.github.atom
* com.kanecheshire.macID-macOS
* com.tinyspeck.slackmacgap
* com.hegenberg.BetterTouchTool
* com.hnc.Discord
* com.googlecode.iterm2
* jp.novi.iPhoneTunnel
* org.virtualbox.app.VirtualBox
* cx.c3.theunarchiver
* org.torproject.torbrowser
* net.freemacsoft.AppCleaner
* ch.sudo.cyberduck
* io.balena.etcher