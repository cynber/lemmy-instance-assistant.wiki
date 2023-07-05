Right now there are two ways to redirect to your home instance. You can either click the button in the Lemmy/Kbin sidebar, or you can use the button in the popup. 

| Sidebar Button | Extension Button |
|----------------|------------------|
|<img src="https://github.com/cynber/lemmy-instance-assistant/assets/26402139/c80b1342-49eb-4b76-9258-c2cd1db22897" width="40%" alt="Sidebar Button">|<img src="https://github.com/cynber/lemmy-instance-assistant/assets/26402139/b67e5b11-09b3-4248-9d74-8b2dc878969e" width="40%" alt="Sidebar Button">|


It is difficult to have the sidebar button load onto the page consistently, and I am expecting more issues as future Lemmy and Kbin updates come out. As the button in the extension has the same functionality, it may be easier to remove the sidebar button entirely rather than deal with various DOM manipulation issues.

Moving forward, please try using the button in the extension popup only so that we can uncover any issues before I go and remove anything.