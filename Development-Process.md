## Process

Dev Branch  -->  Develop --> Main

If you fix a bug or implement a feature, please make your pull request to develop.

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

## Build the project to run on your browser

Currently, there is a separate manifest file for each browser. The main difference is that Firefox and Safari use Manifest 2, while Chrome and Edge use Manifest 3. This means that there are some differences in the APIs used in the manifest and background files. The scripts for Firefox and Safari use Manifest 2, while the scripts for Chrome and Edge use Manifest 3 (files with the `m3-` prefix).

To build the extension, you can run the following command: `sh build.sh`

You can also run `sh build.sh -dev` to build a development version of the extension. THIS IS THE RECOMMENDED COMMAND WHILE TESTING. This extension will have a different colored icon, and it will not delete the build folder after zipping. This should make it easier to test the extension while the live extension is also installed. 

I recommend using the development version while testing, and then using the regular build command when you are ready to publish a new version.


<br/><br/>

## Tips

**How to add a new setting:**

See this commit: https://github.com/cynber/lemmy-instance-assistant/commit/b99576598da0653b5d3af493f9b8e46e7e01b360

You will need to add the setting code to a number of places. The `settings.html` & `settings.js` files are specific to the settings page, where the user can modify the settings. The other files are places where default settings are stored for resets, initialization, and error handling.






<br/><br/>


## Styling

### Colors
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

## Testing

The following features are tested before publishing a new version:

- first install
  - [ ] NO INSTANCE warning should appear in popup & sidebar
  - [ ] should set default settings (check settings page)
  - [ ] instance name should be unknown in popup & sidebar
  - redirect buttons should not work
    - [ ] redirect button in popup
    - [ ] redirect button in community sidebar
    - [ ] redirect button in browser sidebar

  - once home instance is added, redirect button should still fail when run on home instance
    - [ ] redirect button in popup
    - [ ] redirect button in browser sidebar
  - redirect button should work on foreign instance
    - [ ] redirect button in popup
    - [ ] redirect button in community sidebar
    - [ ] redirect button in browser sidebar

- community sidebar
  - should show up on community pages
    - [ ] regular Lemmy UI      https://lemdro.id/c/lemdroid
    - [ ] Alexandrite Lemmy UI  https://a.lemdro.id/lemdro.id/c/lemdroid
    - [ ] Photon Lemmy UI       https://nu.lemdro.id/c/lemdroid
    - [ ] regular Kbin UI       https://kbin.social/m/ubc
  - should not show up when on home instance
    - [ ] regular Lemmy UI
    - [ ] Alexandrite Lemmy UI
    - [ ] Photon Lemmy UI
    - [ ] regular Kbin UI
  - should include 'how to change' steps (unless disabled in settings)
    - [ ] regular Lemmy UI
    - [ ] Alexandrite Lemmy UI
    - [ ] Photon Lemmy UI
    - [ ] regular Kbin UI

- Popup menu:
	- [ ] instance name appears correctly
	- [ ] instance type appears correctly
	- [ ] settings button works
	- [ ] search bars work with enter AND click
	- [ ] 'change my home instance'
		- [ ] no input exits normally
		- [ ] bad input rejected
		- [ ] good input works
	- [ ] type toggle works
	- [ ] instance values copy as intended

- Browser Sidebar menu:
	- [ ] instance name appears correctly
	- [ ] instance type appears correctly
	- [ ] settings button works
	- [ ] search bars work with enter AND click
	- [ ] 'change my home instance'
		- [ ] no input exits normally
		- [ ] bad input rejected
		- [ ] good input works
	- [ ] type toggle works
	- [ ] instance values copy as intended

- Community not found page: https://lemmy.ca/c/fakeCommunity@example.com
  - [ ] sample idetifiers are rendered properly in help text
  - [ ] search is triggered correctly (check text in search field for `!fakeCommunity@example.com`)
  - [ ] 'Open community in foreign instance' works 
  - [ ] 'Go to my home instance' works & home instance is listed correctly

- Improved `/communities` page
  - [ ] Does NOT appear in home instance
  - [ ] Does NOT appear in foreign instance where you are signed in
  - [ ] Does appear in foreign instance without sign-in

- Right-click context menu: https://lemmy.ca/post/1282303
  - [ ] Does appear for lemmy/kbin related links
  - [ ] Does appear and work for image posts
  - [ ] Does function for lemmy/kbin related links
  - [ ] Does NOT appear on other links

- Settings page:
	- Home Instance URL
		- [ ] bad inputs rejected and alerted for home instance URL
		- [ ] good inputs accepted and reflected in popup
	- Home instance type
		- [ ] toggle works, reflected in popup
	- Instance List
		- [ ] values accurately reflected in popup
	- [ ] Hide Lemmy Sidebar works as intended
	- Functionality
		- [ ] TOGGLE buttons in community sidebar works
		- [ ] TOGGLE community not found page works
	- Misc
		- [ ] Open search results on lemmyverse.net works

- Post to Lemmy

| Site | Type | Status |
|-|-|-|
| [Arstechnica](https://arstechnica.com/tech-policy/2023/05/mastodon-fixes-confusing-sign-up-process-to-attract-users-fleeing-twitter/) | 📰 News | Working |
| [Reuters](https://www.reuters.com/technology/mastodon-what-is-social-network-hailed-twitter-alternative-2022-11-07/) | 📰 News | Working |
| [BBC](https://www.bbc.com/rd/blog/2023-07-mastodon-distributed-decentralised-fediverse-activitypub) | 📰 News | Working |
| [CBC](https://www.cbc.ca/news/business/twitter-journalist-suspend-1.6688110) | 📰 News | Working |
| [Toronto Star](https://www.thestar.com/opinion/contributors/why-the-cbc-should-quit-twitter-and-run-its-own-mastodon-server/article_fbb839ff-75c9-56e0-968e-5b639233f0eb.html) | 📰 News | Working |
| [WashingtonPost](https://www.washingtonpost.com/technology/2022/12/17/how-to-join-mastodon/) | 📰 News | Working |
| [Medium](https://washpost.engineering/heres-how-the-washington-post-verified-its-journalists-on-mastodon-7b5dbc96985c) | 📝 Articles | Working |
| [Substack](https://www.staygrounded.online/p/a-simple-guide-to-mastodon-and-the) | 📝 Articles | Working |
| [YouTube (Real Grumpy Cat)](https://www.youtube.com/watch?v=INscMGmhmX4) | ▶️ Video | Working, could be improved |
| [Twitch](https://www.twitch.tv/videos/1053065186?collection=OFzLL7vJYBbfiw) | ▶️ Video | Working, could be improved |
| [Vimeo](https://vimeo.com/channels/bestofstaffpicks): None linked, pick one | ▶️ Video | Working, could be improved |
| [Amazon Product](https://www.amazon.ca/):  None linked, pick one | 🛍️ Shopping | Working |
| [Stack Overflow](https://stackoverflow.com/questions/11227809/why-is-processing-a-sorted-array-faster-than-processing-an-unsorted-array) | 💻 Forum | Working, could be improved |
| [Imgur](https://imgur.com/gallery/seUsnkl) | 📷 Images | Working, could be improved |
| [Instagram Account](https://www.instagram.com/world_record_egg/) | 🙌 Social | Working, could be improved |
| [Instagram Post](https://www.instagram.com/p/BsOGulcndj-/) | 🙌 Social | Working |
| [Mastodon Post](https://mstdn.ca/@chad/109422381685580054) | 🙌 Social, Fediverse | Working, could be improved |


<br/><br/>

# Other resources
- [Firefox Extension Guide](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Your_first_WebExtension)
- [Firefox APIs](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json)
- [Chrome APIs](https://developer.chrome.com/docs/extensions/reference/)
- [Lemmy docs](https://join-lemmy.org/docs/contributors/04-api.html)