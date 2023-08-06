Welcome to the lemmy-instance-assistant wiki!

<br/>

# Recent Updates:
  - You can now customize the instance list to match which instances you actually use. This should be helpful for those that have accounts on different instances.
  - Added a settings page so that you can turn off features that you don't want active
  - Added buttons for helpful tools that let you explore Lemmy/Kbin communities (with lemmyverse.net), and search across Lemmy sites (with search-lemmy.com).
  - Added a sidebar for those that prefer it (works on Firefox, Chrome & Opera; Edge doesn't have sidebars yet but the code is there)
  - Fix for issues with the search trigger on the community not found page (thank-you to [whqwert](https://github.com/whqwert)!)
  - Various bugfixes, small theme changes, and improved wording

<br/>

# Future Plans:
  - fix issue with communitynotfoundpage
  - Adding features from [LemmyTools Userscript](https://github.com/howdy-tsc/LemmyTools), with help from /u/howdy@thesimplecorner.org
  - Adding icons and simplifying the design, as the menus are getting very wordy
    - settings to limit onboarding / help instructions
  - Adding support for alternative front ends, such as Alexandrite ([14](https://github.com/cynber/lemmy-instance-assistant/issues/14))
  - Ability to have multiple 'home instances'. Initially, this may be done with the context menu.
  - Finishing the setup so that people can contribute translations / other languages to the extension.
  - Getting the extension on Opera (no immediate plans, but this would be good to have)
  - Redirect any links with your home instance and /r/ to either /c/ or /m/ depending on settings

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

## Other Projects
* Features were pulled from LemmyTools with the help of howdy@thesimplecorner.org. It was originally created by howdy@thesimplecorner.org & @cwagner@lemmy.cwagner.me

## Data
* Community search is powered by lemmyverse.net
* Content search is powered by search-lemmy.com

## Images & Icons
* Icon from <a href="https://www.flaticon.com/free-icons/lemming" title="lemming icons">Lemming icons created by Freepik - Flaticon</a>
* Copy icon from <a href="https://www.flaticon.com/free-icons/ui" title="ui icons">Ui icons created by Radhe Icon - Flaticon</a>
* External link icon from <a href="https://www.flaticon.com/free-icons/external-link" title="external link icons">External link icons created by Bharat Icons - Flaticon</a>