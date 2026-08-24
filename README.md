# umami

An e621 browser extension

The code is awful and old, it was a simple script that grew out of control

## Build

### Requirements
 - node 10
 - npm 6
 
### Steps
 - run `npm ci` to install dependencies
 - run `npx gulp` to build the dist folder
 - run `npx gulp zip` to zip the addon
 - run `npx gulp firefox` to build the firefox addon
 - run `npx gulp chrome` to build the chrome addon

# Quick start (for when the "Releases" are outdated):

### To install (chrome):
----
1. Download this repo as a zip.
2. Extract the zip
3. Go to your browsers `manage extensions` page
4. Turn on `developer mode`
5. Click `Load unpacked` and point the the folder called **`src`** inside the folder you extracted

<del>
### To install (Firefox Developer Edition):~
----
* You need the [development version of Firefox](https://www.mozilla.org/en-US/firefox/developer/) to be able to have the extension perminently (otherwise you must load it as a "Temporary Add-on" which will get deleted it when you restart firefox)
1. Download this repo as a zip.
2. Type `about:config` in the address bar
3. Click `Accept the Risk and Continue`
4. search for `xpinstall.signatures.required` and click the toggle button on the right to set it to `false`
5. Go to your browsers `Manage Your Extensions` page at `about:addons`
6. Click the **gear icon** then `Install Add-on From File...` then point to the .zip file you downloaded

### To install (Firefox):
----
* Not recommended as it will delete the extension on reload
1. Download this repo as a zip.
2. Go to your browsers `Manage Your Extensions` page at `about:addons`
3. Click the **gear icon** then `Debug Add-ons` then point to the .zip file you downloaded
4. Click the `Load Temporary Add-on..` then point to the .zip file you downloaded
</del>