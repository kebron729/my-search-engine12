AI Mode
All
Videos
Images
News
Short videos
Shopping
More
Sign in

AI Mode Conversation

       
You said: uyouenhanced ios latestuyouenhanced ios latest

The latest version of uYouEnhanced for iOS/iPadOS is v21.20.4-3.0.5 (released October 9, 2026), bundling YouTube 21.20.4 and an unofficial uYou 3.0.5 tweak. You can check the changelog and DIY build details on the official uYouEnhanced Releases page.

Key Details

• Compatibility: iOS/iPadOS 16.0+ (built with the iOS 26.5 SDK; avoid iOS 27+).
• Notable Updates: Reworked download pipeline with FFmpegKitNext 9.0.0, added Debug Logs, migrated to YouMod 2.0.0, and included 25 bug fixes.
• Included Tweaks: Comes with uYou, iSponsorBlock, YouPiP, YTUHD, YTAppVersionSpoofer, LowContrastMode, and over two dozen open-source tweaks.
• Installation Note: Google DMCA takedowns mean prebuilt IPAs aren't hosted directly on the official repo—you generally build/inject it yourself via DIY workflows or use third-party sources.
If you want, I can:
• Walk through how to build or sideload it on iOS
• Compare it against lighter alternatives like YouMod or YTLite
• Break down specific tweak settings (like SponsorBlock or PiP)
uYouPlus
uYou Enhanced v21.02.3 Download [uYouPlusExtra] 2026
July 8, 2026 — uYou Enhanced (uYouPlusExtra) v21.02.3: iOS/iPadOS app developed by arichorn (size 121 MB, updated July 08, 2026), forked from uYo...
GitHub
Releases · arichornlover/uYouEnhanced · GitHub
October 9, 2026 — uYouEnhanced Releases: Requires DIY IPA building due to Google DMCA takedowns; spans YouTube bases v19.14.2 to v21.20.4 and uYou v...
GitHub
GitHub - arichornlover/uYouEnhanced: uYouEnhanced (by @arichornlover) is a continuation of uYou+ (made by @qnblackcat) with so much more features and mainly built for sideloaded users! · GitHub
October 9, 2026 — uYouEnhanced: fork of uYou+ by arichornlover for sideloaded users on iOS/iPadOS 16.0+. Features: includes uYou, iSponsorBlock, You...
GitHub
v21.20.4-3.0.5 + uYouEnhanced Features #1013 - GitHub
Oct 9, 2026 — Release Information. Current YouTube Version: v21.20.4. Current uYou Version: v3.0.5 (Unofficial Update of 3.0.4) Current App Comp...
AppDB
Independent marketplace for iOS, iPadOS, MacOS, Apple devices. Publish your apps for free. Install apps that you want securely and privately - appdb
appdb: Independent marketplace for iOS, iPadOS, MacOS, Apple devices; publish apps for free; install apps securely and privately. ...
AI responses may include mistakes. Learn more
        
       
it works with ios 16.6.1?

Yes, it works with iOS 16.6.1.
The latest version of uYouEnhanced (v21.20.4-3.0.5) requires iOS/iPadOS 16.0 or higher, so iOS 16.6.1 is fully supported.

Installation Options on iOS 16.6.1

Because you are on iOS 16.6.1, you also have an extra advantage over newer iOS versions:
• TrollStore (Recommended): iOS 16.6.1 supports TrollStore, which lets you permanently sign and install the uYouEnhanced .ipa file without needing a PC refresh every 7 days or paying for a developer certificate.
• Standard Sideloading: You can also use tools like SideStore, AltStore, or Sideloadly if you prefer not to install TrollStore.
If you want, I can:
Show you how to build the .ipa file yourself using GitHub ActionsGive a quick rundown on installing via TrollStore vs. AltStore/SideStore

Double-check important info

It's a good idea to check info in multiple places.
DismissLearn how
AI responses may include mistakes. Learn more

where do i get it i have trollstore

Because Google DMCA takedowns prevent pre-compiled .ipa files from being hosted directly on GitHub Releases, you can get the official build for TrollStore in two main ways:

Option 1: Install via the Official AltStore Repo (Easiest)

The developer hosts a direct download link inside their official AltStore repository JSON file. You can grab it directly on your iPhone without a PC:
1. Using a TrollStore package manager (like TrollApps): Add the developer's official repo URL:
https://raw.githubusercontent.com/arichornlover/arichornlover.github.io/main/apps.json
2. Or via your browser: View the Official uYouEnhanced AltSource Page in Safari, tap Download to save the .ipa file to your Files app, and share it directly to TrollStore to install.

Option 2: Build It Yourself via GitHub Actions (Most Reliable)

If the repo link ever goes down or hits bandwidth limits, you can compile a clean .ipa yourself for free using GitHub's servers:
1. Follow the uYouEnhanced Wiki Building Guide to fork the official uYouEnhanced GitHub Repository.
2. Enable Read and Write permissions in your fork's Settings > Actions.
3. Run the Build and Release uYouEnhanced workflow by pasting a direct URL to a decrypted YouTube v21.20.4 .ipa.
4. Download the finished .ipa from your fork's Releases tab and install it via TrollStore.
Tip: Once installed through TrollStore, go to YouTube Settings > uYouEnhanced and enable App Version Spoofer if YouTube ever prompts you to update.
If you want, I can:
• Help you find a decrypted YouTube .ipa source for Option 2
• Walk through fixing Google sign-in issues on sideloaded YouTube builds
AI responses may include mistakes. Learn more
+6
• 
uYouPlus
How to Install uYou+ using TrollStore? - uYouPlus
On your device, go to the following link: https://api.jailbreaks.app/troll. Launch the app, tap “Install TrollStore” share IPA fil...
• 
GitHub
uYouEnhanced (by @arichornlover) is a continuation ... - GitHub
Oct 9, 2026 — uYouEnhanced (by @arichornlover) is a continuation of uYou+ (made by @qnblackcat) with so much more features and mainly built for ...
• 
YouTube·iDevice Central
How to INSTALL TrollStore on Any Compatible iOS Device ...
Jun 29, 2025 — To install an app, tap the plus button in TrollStore, select an IPA file, and tap "Install".
8:14
Show all

opiton 2

To build uYouEnhanced v21.20.4-3.0.5 yourself using GitHub Actions, you will need a free GitHub account and a direct link to a decrypted YouTube v21.20.4 .ipa file.

Step 1: Get a Direct Link to a Decrypted YouTube .ipa

GitHub Actions needs a direct download URL (one that immediately downloads the .ipa file without landing on a webpage or countdown timer).
1. Search for a decrypted YouTube v21.20.4 .ipa on a trusted iOS decrypt site such as Decrypt.day or Armconverter.
2. Start downloading the .ipa in your browser, open your browser's Downloads page, and copy the direct file download URL (the link usually ends in .ipa or contains a temporary token).
	• Alternative: If the site link expires quickly, download the .ipa to your device and upload it to a host that provides direct file links (like Catbox.moe or your own cloud storage with a direct download link).

Step 2: Fork and Configure the Repository

1. Go to the official uYouEnhanced GitHub Repository and click Fork in the top-right corner to create your own copy.
2. In your forked repository, go to Settings > Actions > General.
3. Scroll down to Workflow permissions, select Read and write permissions, and click Save.

Step 3: Run the Build Workflow

1. Click the Actions tab at the top of your forked repository (if prompted, click the green button to enable workflows).
2. On the left sidebar, select Build and Release uYouEnhanced.
3. Click the Run workflow dropdown button on the right.
4. Paste your direct URL for the decrypted YouTube v21.20.4 .ipa into the The direct URL to the decrypted YouTube ipa field.
5. Click Run workflow and wait about 3–5 minutes for the build to finish (you will see a green checkmark when it completes).

Step 4: Download and Install via TrollStore

1. Go back to the main Code tab of your forked repository.
2. Click Releases on the right-hand sidebar to find your newly compiled uYouEnhanced .ipa.
3. Download the .ipa on your iPhone, tap the Share icon, and select TrollStore to install it permanently.
If you want, I can:
Help troubleshoot if the GitHub Actions build failsShow you how to fix Google sign-in issues once installed
This is for informational purposes only. For medical advice or diagnosis, consult a professional. AI responses may include mistakes. Learn more

iosBoom
Home
IPA Library
Signer
Get UDID
Blog

CAD

Login
App library
YouTube
Photo & Video

YouTube
All mods updated to v21.20.4

Version
v21.20.4
Download size
121.2 MB
Platform
iOS
Download IPA
Install via iosBoom
A free Apple certificate is available — install iosBoom for free now.

Get it free

Telegram
Discord
Advertisement
Screenshots
About
Get the official YouTube app on iPhones and iPads. See what the world is watching -- from the hottest music videos to what’s popular in gaming, fashion, beauty, news, learning and more. Subscribe to channels you love, create content of your own, share with friends, and watch on any device. This modded version includes all the latest updates and features, with premium-like enhancements unlocked.

Information
Bundle ID
com.google.ios.youtube
Source
compiledipas
Copyright & DMCA removal requests
iosBoom is a library and archive of apps uploaded or shared by the sideloading community. We do not own, develop, or publish this app, and we are not affiliated with or endorsed by its developer. A listing does not mean the original developer uploaded the app or authorized its distribution. All app rights, names, logos, and trademarks belong to their respective owners.

If you are the rights holder or an authorized representative and believe this listing infringes copyright, send a removal request to the email below. Include the app page URL, identify the copyrighted work and the allegedly infringing material, provide your contact details and signature, and include a good-faith statement that the use is unauthorized and a statement under penalty of perjury that your information is accurate and you are the rights holder or authorized to act for them.

dcma@iosboom.com
iosBoom
Sign your favorite apps on iOS devices with ease. No Mac, one tap.

Telegram
Discord
X
Email
Terms
Privacy
Refund
DMCA
©2026 iosBoom. All rights reserved.

iosBoom

iosBoom·https://iosboom.com
iosBoom
iosBoom is an all-in-one iOS app signing and sideloading platform for iPhone and iPad. Explore a library of more than 10000 apps, games, tools, and utilities, or upload your own IPA file and sign it u
IPA LibraryBrowse and install 15000+ tweaked, premium and third-party iOS apps signed on demand for your device.
IPA SignerFree online IPA signer. Upload your IPA, sign it instantly in your browser, and install on iPhone or iPad. No Mac or Xcode required.
Show more
That page from iosBoom is a pre-compiled, modded YouTube .ipa, not the clean, unmodded decrypted YouTube .ipa required for building uYouEnhanced yourself.

Why You Shouldn't Use This for Option 2

• Already Modded: The description states "All mods updated to v21.20.4" and "This modded version includes all the latest updates..." If you feed an already-modded .ipa into the GitHub Actions workflow, the build will either fail due to duplicate tweaks or cause severe crashes.
• Unknown Source: The listing notes it comes from a third-party uploader (compiledipas). Because you are installing via TrollStore (which bypasses standard iOS sandbox restrictions), you should only install .ipa files you compiled yourself or trust completely.
• Indirect Link: Clicking "Download IPA" on sites like iosBoom usually routes through ad-heavy file hosts or temporary links that GitHub Actions cannot read directly.

What to Do Instead

1. Stick to Clean Decrypts: Only use Decrypt.day or Armconverter to grab a completely untouched, App Store-decrypted YouTube v21.20.4 .ipa for your GitHub Actions build.
2. Or Use Option 1's Direct Repo: If you just want a pre-built file without compiling it yourself, use the official developer's JSON link mentioned earlier—it is much safer than random third-party IPA sites.
If you want, I can:
• Help you extract a working direct URL from Decrypt.day or Armconverter for your GitHub build
• Show you how to verify if an .ipa is clean before installing it with TrollStore
AI responses may include mistakes. Learn more

decrypt.day doesnt have the yt version

If Decrypt.day doesn't list YouTube v21.20.4 in its version history, you have three clean ways to get a compatible decrypted .ipa for your GitHub Actions build:

1. Check Armconverter's Version History (Fastest)

• Go to Armconverter's Decrypted App Store and search for YouTube (id544007664).
• Unlike Decrypt.day, Armconverter often keeps a deeper archive of older point-releases—scroll down to the Version History section to check if 21.20.4 is listed.

2. Use a Slightly Newer Decrypted Version from Decrypt.day

You do not strictly need YouTube 21.20.4 to build uYouEnhanced v21.20.4-3.0.5.
• uYouEnhanced's build script works with newer YouTube v21.x versions (the latest changelog explicitly notes fixes for YouTube 21.29+).
• Grab any recent decrypted v21.x .ipa from YouTube on Decrypt.day—just keep in mind that versions 21.30+ require iOS 17+, so pick an older 21.x build from Decrypt.day's version history that still supports iOS 16.0 (look for the iOS version requirement listed next to each build).

3. Decrypt It Yourself with TrollDecrypt (100% Clean)

Since you already have TrollStore on iOS 16.6.1, you can dump a completely clean, untouched .ipa directly from your own device:
1. Install the official YouTube app from the App Store (on iOS 16.6.1, the App Store will automatically download the last compatible iOS 16 version).
2. Install TrollDecrypt via TrollStore, open it, and select YouTube to generate a clean decrypted .ipa locally.
3. Upload that .ipa to a direct-link file host (like Catbox.moe) and paste the link into your GitHub Actions workflow.
If you want, I can:
• Help you check which specific YouTube version on Decrypt.day still supports iOS 16
• Walk through using TrollDecrypt to dump the .ipa on your iPhone
AI responses may include mistakes. Learn more
+1
• 
GitHub
v21.20.4-3.0.5 + uYouEnhanced Features #1013 - GitHub
Oct 9, 2026 — Fixed: uYou downloads not completing / silent audio-only downloads. Fixed: uYou downloading on YouTube 21.29+. Fixed: 25 community...
• 
Decrypt IPA Store
YouTube on Decrypt IPA Store
Nov 23, 2026 — Download YouTube decrypted ipas version 21.47.6 for Mac Mini, Macbook Air, Macbook Pro and Mac Studio.
• 
Reddit·r/jailbreak
How can I get a decrypted YouTube ipa? : r/jailbreak
March 18, 2025 — You can use trolldecrypt on a standard download of the YouTube app to get a fresh ipa without risking getting malware
Show all

how to download TrollDecrypt

You can download TrollDecrypt directly from its official TrollDecrypt GitHub Releases page or the TrollDecrypt Havoc Listing and install it with TrollStore.

Step 1: Download & Install TrollDecrypt

1. Open the official TrollDecrypt GitHub Releases page in Safari on your iPhone.
2. Under Assets on the latest release, tap TrollDecrypt.tipa to download it.
3. Open your Safari downloads (or the Files app), tap the downloaded TrollDecrypt.tipa file, tap the Share button, and select TrollStore to install it.

Step 2: Decrypt YouTube on Your iPhone

1. Make sure you have the official YouTube app installed from the App Store (on iOS 16.6.1, it will automatically be an iOS 16-compatible version).
2. Open TrollDecrypt from your Home Screen and tap YouTube in the app list.
3. Wait a moment for the decryption to finish.
4. Tap the folder icon in the top-left corner of TrollDecrypt, select your newly generated YouTube .ipa, and use the Share sheet to save it to your Files app.

Step 3: Get a Direct Link for GitHub Actions

Once the .ipa is saved in your Files app, upload it to a host that generates a direct file link (such as Catbox.moe or Litterbox for temporary hosting) and paste that URL into your uYouEnhanced GitHub Actions workflow.
If you want, I can:
• Help you upload the .ipa and verify that your direct download link works with GitHub Actions
• Troubleshoot if TrollDecrypt crashes or throws an error during decryption
AI responses may include mistakes. Learn more
+1
• 
GitHub
Releases · donato-fiore/TrollDecrypt
TrollDecrypt now available on Havoc Application extensions can now be decrypted Users can now decrypt the main binary instead of t...
• 
iPA Library
Download TrollDecrypt iPA for iOS/iPadOS
Apr 9, 2026 — TrollDecrypt is an iPA decrypt tool for TrollStore developed by Donato Fiore. How to use. Download. Choose app you want to decrypt...
• 
Havoc Repo
TrollDecrypt - Havoc Repo
TrollStore Required. SIZE. 3.3 MB. TrollDecrypt. Decrypt your installed applications with TrollDecrypt, an app meant for TrollStor...
Show all

Skip to content
donato-fiore
TrollDecrypt
Repository navigation
Code
Issues
13
 (13)
Pull requests
6
 (6)
Agents
Actions
Projects
Security and quality
Insights
Releases
Tags
On this page
v1.2.4
v.1.2.3
v1.2.2
v1.2.1
v1.2
v1.1
v1.0
Releases
Find a release
v1.2.4
v1.2.4 Latest
@donato-fiore donato-fiore released this May 11
 v1.2.4
 5f9e973
Update entitlements to fix app crash from share sheet (fixes #25) (@PoomSmart)

Contributors
@PoomSmart
PoomSmart
Assets
5
com.fiore.trolldecrypt_1.2.4_iphoneos-arm.deb
sha256:543d291bd2dcea6e39d60ae5f26085f463fe74764bc093e40fffe331d908ff38
3.1 MB
May 11
com.fiore.trolldecrypt_1.2.4_iphoneos-arm64.deb
sha256:3faeb16588b5a71c44e37e1fc421942fdfbecac96a97e6a6561b3ae1ce10524a
3.1 MB
May 11
TrollDecrypt.tipa
sha256:7630fa934f2966cc0b4060024e4e26bad89643492e7325d622309f0ad60a0afc
3.3 MB
May 11
Source code (zip)
May 11
Source code (tar.gz)
May 11
4 people reacted
v.1.2.3
v.1.2.3
@donato-fiore donato-fiore released this Mar 8
 v1.2.3
 08d9de7
Fix application frameworks not decrypting (@lich4)

Contributors
@lich4
lich4
Assets
5
3 people reacted
v1.2.2
v1.2.2
@donato-fiore donato-fiore released this Feb 1
 v1.2.2
 0944fb0
Fix incorrect application selection when searching (@iCrazeiOS)

Contributors
@iCrazeiOS
iCrazeiOS
Assets
5
v1.2.1
v1.2.1
@donato-fiore donato-fiore released this Jan 22
 v1.2.1
 44f4f30
What's new?
Fixed a crash when trying to decrypt on iPads
Assets
5
2 people reacted
v1.2
v1.2
@donato-fiore donato-fiore released this Jan 19
 v1.2
 4a177b5 
TrollDecrypt now available on Havoc
Application extensions can now be decrypted
Users can now decrypt the main binary instead of the entire ipa
Assets
5
v1.1
v1.1
@donato-fiore donato-fiore released this Dec 2, 2023
 v1.1
 e491d1b 
Fix icons not loading
Crash on launch
Crash on file share
Assets
3
8 people reacted
v1.0
v1.0
@donato-fiore donato-fiore released this Nov 30, 2023
 v1.0
 7e2c90a 
First release.

Assets
3
1 person reacted
Footer
© 2026 GitHub, Inc.
Footer navigation
Terms
Privacy
Security
Status
Community
Docs
Contact
Manage cookies
Do not share my personal information

You are on the exact right page! Under v1.2.4 (Latest) > Assets, tap TrollDecrypt.tipa (3.3 MB) to download it.

Quick Next Steps on Your iPhone:

1. Tap TrollDecrypt.tipa in the Assets list to download it in Safari.
2. Open your Safari Downloads (or the Files app), tap TrollDecrypt.tipa, hit the Share button, and select TrollStore to install it.
3. Open TrollDecrypt from your Home Screen, tap YouTube, and wait for it to generate your clean .ipa.
4. Tap the folder icon in the top-left corner of TrollDecrypt to find your decrypted YouTube .ipa and save it to your Files app.
(Note: Ignore the .deb files—those are only for jailbroken devices using package managers like Sileo or Zebra.)
If you want, I can:
• Guide you through uploading the .ipa to get a direct link for GitHub Actions
• Help troubleshoot if TrollDecrypt hits an error during decryption
AI responses may include mistakes. Learn more

do i click main binary only or full ipa

Select Full IPA.

Why Full IPA is Required

• Complete App Bundle: GitHub Actions needs the entire .ipa package—including YouTube's assets, frameworks, Info.plist, and resources—to inject the uYouEnhanced tweaks and repackage it into a working app.
• Main Binary Only only dumps the raw Mach-O executable file (mostly used by developers for reverse engineering), which will cause the uYouEnhanced build workflow to fail.
Once TrollDecrypt finishes generating the Full IPA, tap the folder icon in the top-left corner to save it to your Files app, then upload it to get your direct link for GitHub Actions.
If you want, I can:
• Show you the best free temporary file hosts (like Litterbox) to generate a direct download link for GitHub Actions
• Help you run the GitHub Actions workflow once your .ipa is uploaded
AI responses may include mistakes. Learn more

ok i have the ipa now what?

Now that you have your clean, decrypted YouTube .ipa saved in your Files app, you just need to upload it to get a direct download link and feed it into GitHub Actions.

Step 1: Get a Direct Link for Your .ipa

GitHub's servers need a direct URL to download your .ipa (up to ~150–200 MB). A fast, free option that doesn't require an account is Litterbox:
1. Open Litterbox (Catbox Temporary Hosting) in Safari on your iPhone.
2. Select 1 hour or 12 hours (so the file deletes itself automatically after your build).
3. Tap the upload box, choose Choose File, and select your decrypted YouTube .ipa from your Files app.
4. Once it finishes uploading, copy the direct link it gives you (it will look like https://catbox.moe).

Step 2: Fork and Set Up uYouEnhanced on GitHub

1. Log into a free GitHub account in Safari and open the official uYouEnhanced Repository.
2. Tap Fork (near the top right) > Create fork.
3. On your new forked repository page, tap Settings > Actions > General.
4. Scroll down to Workflow permissions, select Read and write permissions, and tap Save.

Step 3: Run the Build Workflow

1. Tap the Actions tab at the top of your fork (tap the green button to enable workflows if prompted).
2. Select Build and Release uYouEnhanced from the workflow list.
3. Tap Run workflow, paste your litter.catbox.moe/...ipa link into The direct URL to the decrypted YouTube ipa box, and tap the green Run workflow button.
4. Wait about 3–5 minutes for the yellow spinning icon to turn into a green checkmark.

Step 4: Install via TrollStore

1. Go back to your fork's main Code tab and tap Releases (near the bottom on mobile, or right sidebar on desktop view).
2. Download the newly built uYouEnhanced .ipa asset.
3. Open it in your Files app, tap Share, and select TrollStore to install it permanently.
If you want, I can:
Help troubleshoot if GitHub Actions throws an error during the buildShow you how to fix Google sign-in if YouTube blocks login on a sideloaded build
AI responses may include mistakes. Learn more
          
Ask about 
