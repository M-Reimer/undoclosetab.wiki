It sometimes happens that Undo Close Tab just stops working completely. In this case the button just does nothing.

The reason for this is that there is a [bug in Firefox](https://bugzilla.mozilla.org/show_bug.cgi?id=1509701) which can cause your browser session to become corrupted in a way which does not cause any problems with Firefox itself but breaks the [Firefox sessions API](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/sessions).

To revive Undo Close Tab (and other Addons which rely on the sessions API), you can follow the following steps:

**Warning in advance: This will reset your browser session. This means that Firefox starts up without any tab open. So be sure to backup all tabs you want to keep!**

1. Open the Firefox preferences. For example by just entering "about:preferences" into the URL bar
2. The preferences page should start with the "General" category already opened. If not, open it.
3. Uncheck the checkbox "Restore previous session". It should be the first checkbox from top.
4. Restart Firefox
5. Undo Close Tab should be revived now. Feel free to go to your preferences again and recheck the checkbox you just disabled to get your session restored (for as long as it takes to get broken again).