# Project Structure

* `build/`: Built files will appear here when you run the build command. You can test the extension by loading from this folder in to your browser.
* `src`: Contains extension related files
*    |- `_locales/`: Contains translations for the extension (currently not used)
*    |- `img/`: Contains images used in the extension
*    |- `pages-options/`: Contains the options page for the extension
*    |- `pages-popup/`: Contains the popup page for the extension
*    |- `pages-settings/`: Contains the settings page for the extension
*    |- `pages-sidebar/`: Contains the sidebar page for the extension

You should also see a number of manifest files in the root directory, which are specific to each browser. You should also see two sets of files for the background and content scripts. 

The build command will combine all of these files depending on the requirements of each browser. They will be renamed in a consistent format.

<br/><br/>

# Building

Currently there is a separate manifest file for each browser. However the main difference is that Firefox and Safari use Manifest 2, while Chrome and Edge use Manifest 3. This means that there are some differences in the APIs used in the manifest file, as well as how the background / content scripts are used.

This is also why there are two sets of background / content scripts. The scripts for Firefox and Safari use Manifest 2, while the scripts for Chrome and Edge use Manifest 3 (files with the `m3-` prefix).

To build the extension, you can run the following command: `sh build.sh`

You can also run `sh build.sh -dev` to build a development version of the extension. This will have a different colored icon, and it will not delete the build folder after zipping. This should make it easier to test the extension while the live extension is installed. 

I recommend using the development version while testing, and then using the regular build command when you are ready to publish a new version.


<br/><br/>


# Testing

The following features should be tested before publishing a new version:
* TODO: Add testing instructions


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

# Other resources
- [Firefox Extension Guide](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Your_first_WebExtension)
- [Firefox APIs](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json)
- [Chrome APIs](https://developer.chrome.com/docs/extensions/reference/)
- [Lemmy docs](https://join-lemmy.org/docs/contributors/04-api.html)