# Project Structure

* `build/`: Built files will appear here when you run the build command. You can test the extension by loading from this folder in to your browser.
* `src/`: directory for extension related content
*    |- `_locales/`: directory for translations (currently not used)
*    |- `img/`: directory for images used by the extension
*    |- `pages-options/`: Contains the options page
*    |- `pages-popup/`: Contains the popup page
*    |- `pages-search/`: Contains the search page
*    |- `pages-settings/`: Contains the settings page
*    |- `pages-sidebar/`: Contains the sidebar page
* `background.js`: script that runs in the background while extension is installed (this is the M2 version, used in Firefox & Safari)
* `content-communityNotFound.js`: script that runs on the Lemmy community not found page
* `content-general.js`: script that runs on specific lemmy/kbin pages
* `content-sidebar.js`: script that adds a redirect button to the sidebar on Lemmy and Kbin communities
* `m3-background.js`: script that runs in the background while extension is installed (this is the M3 version, used in Chrome, Edge, and Opera)
* `styles.css`: these are the global styles, used by the various `pages-...` files above
* `utils.js`: these are functions used by all the scripts above, containing many of the frequently used functions (ex. get/set settings values from storage, generating a redirect URL, checking the type of site the user is on, etc.)

You should also see a number of manifest files in the root directory, which are specific to each browser.

The build command will combine all of these files, depending on the requirements of each browser. They will be renamed in a consistent format.

<br/><br/>

# Build the project to run on your browser

Currently, there is a separate manifest file for each browser. The main difference is that Firefox and Safari use Manifest 2, while Chrome and Edge use Manifest 3. This means that there are some differences in the APIs used in the manifest and background files. The scripts for Firefox and Safari use Manifest 2, while the scripts for Chrome and Edge use Manifest 3 (files with the `m3-` prefix).

To build the extension, you can run the following command: `sh build.sh`

You can also run `sh build.sh -dev` to build a development version of the extension. THIS IS THE RECOMMENDED COMMAND WHILE TESTING. This extension will have a different colored icon, and it will not delete the build folder after zipping. This should make it easier to test the extension while the live extension is also installed. 

I recommend using the development version while testing, and then using the regular build command when you are ready to publish a new version.


<br/><br/>

# Theme / Consistency

## Colors
```
  --color-bg-1: #1f1f1f;
  --color-bg-2: #252525;
  --color-bg-3: #111111;
  --color-text: #e0e0e0;
  --color-btn: #363636;
  --color-btn-hover: #3e4347;
  --color-btn-active: #4b5156;
  --color-btn-redirect: #5f35ae;
  --color-btn-redirect-hover: #6a3ebc;
  --color-btn-redirect-active: #7546ca;
  --color-btn-tools: #054da7;
  --color-btn-tools-hover: #0e5abf;
  --color-btn-tools-active: #1668d7;
  --color-btn-change: #571a1a;
  --color-btn-change-hover: #6b1a1a;
  --color-btn-change-active: #7f1a1a;
```

<br/><br/>

# Testing

The following features should be tested before publishing a new version:
- sidebar buttons
  - should show up on a Lemmy community
    - regular Lemmy UI
    - Alexandrite frontend
    - Photon frontend
  - should show up on a Kbin community
  - should not show up when on home instance
    - regular Lemmy UI
    - Alexandrite Lemmy UI
    - Photon Lemmy UI
    - Kbin UI
- 




<br/><br/>

# Other resources
- [Firefox Extension Guide](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Your_first_WebExtension)
- [Firefox APIs](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json)
- [Chrome APIs](https://developer.chrome.com/docs/extensions/reference/)
- [Lemmy docs](https://join-lemmy.org/docs/contributors/04-api.html)