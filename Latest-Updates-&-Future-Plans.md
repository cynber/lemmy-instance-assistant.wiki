## Changes:
  - Added support for Kbin
  - Fixed issue where button wouldn't load when navigating to a community within Lemmy (fix is only on Firefox version for now).    
  - (NEW) Right-click context menu on Lemmy/Kbin community links to let you open them directly. You can test them out here: https://lemmy.ca/post/1282303. This is also only on Firefox for now.
  - (NEW) Information and buttons added to "Community Not Found" error pages to let you fetch the community or open it elsewhere.
  - Updates to sidebar button to state the current selected instance and provide more detailed instructions as a dropdownList
  - Refactored the code to remove more unnecessary permissions.
  - Another pile of bugfixes, UI improvements, and better wording for instructions.

## Future Plans:
  - Bringing over the new changes to Google Chrome. Since chrome requires Manifest 3, I still need to iron out some issues with the service workers. The missing features are all related to the background processes that are running on the Firefox version. 
  - Pushing to other browsers. Microsoft Edge needs some more testing and I'm looking into other browsers. Unfortunately I don't have a device that can sign the extension for Safari, so I will need some help porting that over. There are tools available for that so it shouldn't be too hard :)
  - Setting up a proper Settings page to allow users to turn off features that they don't like
  - Either fixing the options page, or removing it entirely
  - Finishing the setup so that people can contribute translations / other languages to the extension.
  - Adding an option to save your own instances to the popup, for those that have multiple home instances.