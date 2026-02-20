### How can I disable Vimium on certain sites, like Gmail?

Click on the Vimium icon in your Chrome's toolbar. From there you can permanently exclude the current site.  Or, if you prefer to mix Vimium's shortcuts with the page's own shortcuts, then you can add a more sophisticated set of [exclusion rules](https://github.com/philc/vimium/wiki/Disabling-Vimium).

You can also view and edit all of the sites for which Vimium has been disabled on the options page.

### How can I use Vimium on `file://...` URLs?

Visit `chrome://extensions`, click on the "Details" button next to Vimium, and check the box *Allow access to file URLs*.

### Why doesn't Vimium work on the Chrome Store or URLs starting with chrome://?

Chrome disables all extensions on these pages, for security reasons. There's no way for Vimium or any extension to run on those pages.

### Why does the Vimium extension require so many Chrome permissions?

Vimium's basic functionality requires that the Vimium javascript be loaded into every page. Vimium requires access to bookmarks and history because it has a UI which replaces Chrome's URL bar (called the "Vomnibar bar") which autocompletes queries with suggestions from bookmarks and history. Vimium never talks to any servers and does absolutely nothing with the data. Also see the [privacy policy](https://github.com/philc/vimium/wiki/Privacy-policy).

### Can Vimium focus Chrome's Omnibox for me?

Unfortunately this [isn't supported](http://stackoverflow.com/questions/5103218/goolge-chrome-extensions-set-focus-to-omnibar) by Chrome's extension API. However, Vimium has its own implementation of the Omnibox (called the Vomnibar) which is chock-full of hotkey goodness. Hit `o` to access it. Note though that the Omnibox can be accessed via Chrome's default shortcuts to focus on the Omnibox (namely `Ctrl-l` and `Alt-d`).

### Why does Vimium have its own Vomnibar/Omnibox?

The Omnibox is the URL box in Chrome. It's super handy, but you can't access it using Vimium's shortcuts. This is due to a limitation in Chrome's extension API. We can't script Chrome's omnibox in any way. In fact, we can't even focus/unfocus it programmatically.

As a workaround, Vimium has a lightweight replacement for Chrome's Omnibox. It's easy to focus using a single keyboard shortcut, and it has a powerful and very practical completion system. You can also use it to help you jump to any tab or bookmark.

### Can Vimium's Vomnibar use the custom search engines I've defined in the browser?

No -- unfortunately [extensions cannot access](https://code.google.com/p/chromium/issues/detail?id=70700) the custom search engines which have been configured in the browser.

However, there's a workaround: [here are instructions](https://github.com/philc/vimium/wiki/Search-Engines) for quickly setting up custom search engines in Vimium's Vomnibar.

###  Why, once I hit "gs" for viewing page source, Vimium does not work on newly opened source page view tab?

This is because chrome doesn't allow extensions to run on tabs which are in "view source" mode.

### How can I get Vimium to work on Chrome's New-Tab Page?

This is not possible, because Chrome does not allow extensions to run on its new tab page, or the new tab pages provided by other extensions.

Vimium can provide its own new tab page. See this section of the [README](https://github.com/philc/vimium/blob/master/README.md#how-to-allow-vimium-to-work-on-new-tab-pages) for details.

### Why can't I remap Ctrl-N and similar keys on Linux and Windows?

Browsers won't let extensions like Vimium interfere with certain application-level key bindings.

### Can Vimium work on tabs which are showing PDF files?

Unfortunately no. Browsers do not support extensions running on their PDF viewer pages.