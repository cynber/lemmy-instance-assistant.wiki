Welcome to the lemmy-instance-assistant wiki!

<br/>

# Recent Updates:
  - Added support for Kbin
  - Fixed issue where button wouldn't load when navigating to a community within Lemmy (fix is only on Firefox version for now).    
  - (NEW) Right-click context menu on Lemmy/Kbin community links to let you open them directly. You can test them out here: https://lemmy.ca/post/1282303. This is also only on Firefox for now.
  - (NEW) Information and buttons added to "Community Not Found" error pages to let you fetch the community or open it elsewhere.
  - Updates to sidebar button to state the current selected instance and provide more detailed instructions as a dropdownList
  - Refactored the code to remove more unnecessary permissions.
  - Another pile of bugfixes, UI improvements, and better wording for instructions.

<br/>

# Future Plans:
  - Bringing over the new changes to Google Chrome. Since chrome requires Manifest 3, I still need to iron out some issues with the service workers. The missing features are all related to the background processes that are running on the Firefox version. 
  - Pushing to other browsers. Microsoft Edge needs some more testing and I'm looking into other browsers. Unfortunately I don't have a device that can sign the extension for Safari, so I will need some help porting that over. There are tools available for that so it shouldn't be too hard :)
  - Setting up a proper Settings page to allow users to turn off features that they don't like
  - Either fixing the options page, or removing it entirely
  - Finishing the setup so that people can contribute translations / other languages to the extension.
  - Adding an option to save your own instances to the popup, for those that have multiple home instances.

<br/>

# FAQ

### Why can't I jump to the same post on my home instance?

When you view the same post on different instances, the links may look like this: [https://lemmy.ca/post/634937](https://lemmy.ca/post/634937) vs. [https://lemmy.world/post/79489](https://lemmy.world/post/79489). Currently, there doesn't seem to be a way to determine what the post's URL will be on your home instance,

Due to this, there is no way to link to the post on your home instance. Instead, we can generate links to community pages, such as:
* The community you are currently viewing
* The community that where the original post was made

I chose the first option, since that would make it easier to find the post again.

### Did you spot a button to "Open post in my home instance"?
You may sometimes see a button to "Open post in my home instance". This should only show up when the original post was on your home instance. You can get the same functionality by clicking the little "Fediverse" icon under the post title. For example, the button should show up on this page: [https://lemmy.world/post/79489](https://lemmy.world/post/79489).

If post links become possible in a future update, I will revisit this issue.

<br/>

# Credits
* Icon from <a href="https://www.flaticon.com/free-icons/lemming" title="lemming icons">Lemming icons created by Freepik - Flaticon</a>
* Copy icon from <a href="https://www.flaticon.com/free-icons/ui" title="ui icons">Ui icons created by Radhe Icon - Flaticon</a>
* External link icon from <a href="https://www.flaticon.com/free-icons/external-link" title="external link icons">External link icons created by Bharat Icons - Flaticon</a>