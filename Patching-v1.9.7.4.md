# 1. Maintenance
When a new release of Torbutton becomes available, we pull the change to this repository's master branch, make a new branch out of the new release, apply our patch, commit the change to the new branch and tag the commit for later use.  
e.g. When a new release 1.9.7.4 is available, we take the following steps to update this repository.
```bash
git checkout -b 1.9.7.4-branch 1.9.7.4
# apply patch (Please refer to Patching section)
...
git commit -m "patched some stuff"
# tag and sign the last commit
git tag -a "1.9.7.4-jondo" [last commit hash]
git config --local user.signingkey [gpgkey hash]
git tag -s "1.9.7.4-jondo" -m "patched some stuff"
# push to remote
git push origin 1.9.7.4-branch
git push --tags
```

# 2. Patching
Differences between Jondobutton and Torbutton can easily be seen by comparing their source codes. (Please compare the same version, e.g., `git checkout 1.9.7.4` in torbutton, `git checkout 1.9.7.4-jondo` in JonDoButton)  
Open up 'src' directories in both projects in your favorite diff viewer.  

## Most of those differences are just brand-related strings.  
These strings can be changed automatically.
```bash
 git grep -l 'About Torbutton' | xargs sed -i 's/About Torbutton/About JonDo addon/g'
 git grep -l 'About Tor Browser' | xargs sed -i 's/About Tor Browser/About JonDoBrowser/g'
 git grep -l 'About Tor' | xargs sed -i 's/About Tor/About JonDoBrowser/g'
 git grep -l 'TorBrowser' | xargs sed -i 's/TorBrowser/JonDoBrowser/g'
 git grep -l 'Tor Browser' | xargs sed -i 's/Tor Browser/JonDoBrowser/g'
 git grep -l 'Tor-Browser' | xargs sed -i 's/Tor-Browser/JonDoBrowser/g'
 git grep -l 'Tor Project' | xargs sed -i 's/Tor Project/JonDos GmbH/g'
 git grep -l 'Firefox and the Firefox logos are trademarks of the Mozilla Foundation.' | xargs sed -i 's/Firefox and the  Firefox logos are trademarks of the Mozilla Foundation./JonDoBrowser and the JonDoBrowser logos are trademarks of JonDos GmbH, Germany./g'
 git grep -l 'Tor-Projekt' | xargs sed -i 's/Tor-Projekt/JonDos GmbH/g'
```

## Addon Information - [install.rdf](../tree/master/src/install.rdf)  
```xml
 <em:name>JonDoFox</em:name>  
 <em:creator>JonDos GmbH</em:creator>  
 <em:id>info@jondos.de</em:id>  
 <em:version>1.9.7.4</em:version>  
	...  
 <em:homepageURL>https://anonymous-proxy-servers.net/en/jondofox.html</em:homepageURL>  
```

## Language Packs - [chrome.manifest](../tree/master/src/chrome.manifest), [chrome.manifest.jar](../tree/master/src/chrome.manifest.jar), [chrome.manifest.nojar](../tree/master/src/chrome.manifest.nojar)  
Currently only English and German are supported by JonDoButton.  

## Proxy Preferences - [preferences.js](../tree/master/src/defaults/preferences/preferences.js)  
```javascript
pref("extensions.torbutton.test_url_interactive", "https://ip-check.info/?lang=__LANG__");
...
pref("extensions.torbutton.use_nontor_proxy",true);
...
pref("network.proxy.type", 1);
pref("network.proxy.ssl", "127.0.0.1");
pref("network.proxy.ssl_port", 4001);
pref("network.proxy.socks", "127.0.0.1");
pref("network.proxy.socks_port", 4001);
pref("network.proxy.http", "127.0.0.1");
pref("network.proxy.http_port", 4001);
pref("network.proxy.ftp", "127.0.0.1");
pref("network.proxy.ftp_port", 4001);
pref("network.proxy.backup.ssl", "127.0.0.1");
pref("network.proxy.backup.ssl_port", 4001);
pref("network.proxy.backup.socks", "127.0.0.1");
pref("network.proxy.backup.socks_port", 4001);
pref("network.proxy.backup.ftp", "127.0.0.1");
pref("network.proxy.backup.ftp_port", 4001);
```

## Menu Popup Items - [popup.xul](../tree/master/src/chrome/content/popup.xul)  
We don't need 4 menu items, so we just delete them.  
torbutton-new-identity, torbutton-new-circuit, torbutton-cookie-protector, torbutton-networksettings  

## Replace icons [/src/chrome/skin](../tree/master/src/chrome/skin)  
about-wordmark.png, default256.png, tor-16.png, tor-24.png, tor-disabled-16.png, tor-disabled-24.png, tor-enabled-16.png, tor-enabled-24.png, tor-update-16.gif, tor-update-24.gif

## Manually edit brand-related strings. - [aboutTor](../tree/master/src/chrome/content/aboutTor/), [en](../tree/master/src/chrome/locale/en), [de](../tree/master/src/chrome/locale/de)  

# 3. Development/Deploying  
## Development  
Currently this repository has only master branch.  
When a new version of torbutton is released, there are 2 ways to update this repository.  
You can compare the last 2 versions of torbutton and manually make that changes to this master branch.  
Or you can merge the torbutton's master branch to this repository's master branch and create a new workspace branch to work and apply patch.  
## Before deploying  
After patch, **PLEASE TAG IT** so that it can be used in jondobrowser-build.  
Currently, jondobrowser-build uses "1.9.7.4-jondo" tag to build JonDoBrowser, because Torbrowser uses Torbutton-1.9.7.4.  
This version may change in future releases, so keep in mind that tagname should also change according to this version.  
For example, if Torbrowser 8.0 uses Torbutton 2.0.0.0, then changes should be tagged as 2.0.0.0-jondo.  
This version can be obtained in torbutton's [config](https://gitweb.torproject.org/builders/tor-browser-build.git/tree/projects/torbutton/config) file.  
## Deploying  
If you want to test the changes quickly, you don't need to go through tag and build.  
Just zip the files and directories inside `src` directory. (Don't use .tar.gz)  
And change its filename to `info@jondos.de.xpi`.  
Now copy this file into the following directories in local JonDoBrowser.  
For Windows and Linux,  
`[JonDoBrowser installation directory]/Browser/JonDo/`  
`[JonDoBrowser installation directory]/Browser/JonDoBrowser/Data/Browser/profile.default/extensions/`  
For OSX,  
`[JonDoBrowser app bundle directory]/Contents/MacOS/JonDo/`  
`[JonDoBrowser app bundle directory]/Contents/Resources/distribution/extensions/`  
