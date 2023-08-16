Welcome to the lemmy-instance-assistant wiki!

<br/>

# Changes with v1.2.4:
  - search for communities through Lemmyverse.net or for posts through lemmy-search directly from the popup or sidebar
  - First feature pulled from LemmyTools! You now have the option to hide the Lemmy sidebar, so you have more room for posts (more LemmyTools features to come!)
  - Replaced non-functional 'subscribe' button on foreign `/communities` pages to make them useful (only when no account is signed in, so not to replace something functional)
  - Initial support for Alexandrite & Photon frontends. Test them here: 
    - Alexandrite: https://a.lemdro.id/c/lemdroid
    - Photon: https://nu.lemdro.id/c/lemdroid
    - New 'communityNotFound' button to account for alternate frontends: https://lemmy.ca/c/lemdroid@nu.lemdro.id
  - Fix for generated link on CommunityNotFound pages
  - Biggest change was behind the scenes: Completely refactored the code to move repetitive functions to a utils.js file. Should be a lot easier for people to collaborate and to maintain

<br/>

# Future Plans:

For the most up to date information, see the [issues](https://github.com/cynber/lemmy-instance-assistant/issues) or the [project road map](https://github.com/users/cynber/projects/1)

Cool new updates being discussed
- opening posts in home instance
- When not on lemmy/kbin site, ability to "post to lemmy/Kbin" or to check if a link has already been posted
- Reddit migrator tool, similar to mobile site tool in Voyager frontend
- Prepping for Firefox Mobile app, now that they are [opening mobile up to all extensions](https://blog.mozilla.org/addons/2023/08/10/prepare-your-firefox-desktop-extension-for-the-upcoming-android-release/)!
- Keyboard hotkeys, possibly collaborating with someone that already implemented something similar

<br/>

# FAQ

### What features are going to be implemented?

As new features are discussed, they usually fall under 3 categories
- related to cross instance functionality: These are features that are better served by a browser extension as settings/abilities need to extend past any particular instance
- should be in Lemmy/Kbin core, but isn't being implemented in the next 4 months
- should be in Lemmy/Kbin core, and will not be worked on for this extension

While we will look at most issues, some issues are better left to be implemented in core. As Lemmy and Kbin are open source projects, you are able to request features directly.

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

## Other Projects
* Features were pulled from LemmyTools with the help of howdy@thesimplecorner.org. It was originally created by howdy@thesimplecorner.org & @cwagner@lemmy.cwagner.me

## Data
* Community search is powered by lemmyverse.net
* Content search is powered by search-lemmy.com

## Images & Icons
* Icon from <a href="https://www.flaticon.com/free-icons/lemming" title="lemming icons">Lemming icons created by Freepik - Flaticon</a>
* Copy icon from <a href="https://www.flaticon.com/free-icons/ui" title="ui icons">Ui icons created by Radhe Icon - Flaticon</a>
* External link icon from <a href="https://www.flaticon.com/free-icons/external-link" title="external link icons">External link icons created by Bharat Icons - Flaticon</a>