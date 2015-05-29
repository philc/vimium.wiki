This page describes features in version 1.52+, not version 1.51.

The vomnibar is Vimium's version of Chrome's omnibox.  It has three modes:

- **Omni mode**: In "omni" mode, the vomnibar is used for selecting history entries, bookmarks and domains, for queries with the default search engine and for queries with custom search engines.  Search engines can be configured on options page.  The default keyboard bindings are `o` and `O`.

- **Bookmark mode**:  Bookmark mode is much like omni mode, except only bookmarks offered for selection.  The default keyboard bindings are `b` and `B`.

- **Tabs mode**: In tabs mode, open tabs can be selected.  The default binding is `T`.

This page describes tips and tricks and advanced usage of the vomnibar.

## Tabs Mode

The only trick to using tabs mode is that, when first opened, the tabs in the vomnibar are ordered by recency.  Therefore,

```
T<Tab><Enter>
```

visits the most recently-visited tab.

## Bookmarks Mode

The only trick to using bookmarks mode is that `/` has a special meaning.  After typing `/`, bookmark folders are included in the listing, so bookmarks can be selected by folder.

For example, a query like

```
/mob weath
```

might be useful for picking out bookmarks related to the weather in the "Mobile bookmarks" folder.

## Omni Mode

If none of the suggestions are selected, then Vimium sends the query to the default search engine.

#### Domains in Omni Mode

If only one query term is present, then Vimium searches previously-visited domains and offers its best match as the first selection.  For example, the query `face` is likely pull up a domain such as `www.facebook.com` as the first selection.

#### Custom Search Engines in Omni Mode

Custom search engines can be configured on the options page.  Here's one possible configuration:

```
# Wikipedia.
w: http://en.wikipedia.org/w/index.php?title=Special:Search&search=%s Wikipedia

# Google.
g: https://www.google.com/search?q=%s Google
l: https://www.google.com/search?btnI&q=%s I'm feeling lucky...
j: https://www.google.com/search?q=javascript+%s Javascript

# Youtube.
y: http://www.youtube.com/results?search_query=%s Youtube

#DuckDuckGo
d: https://duckduckgo.com/?ia=about&q=%s DuckDuckGo
```

(Descriptions -- the last field -- are optional.)

Custom search engines are used much as they are in Chrome's omnibox.  A query such as

```
w lake victoria
```

sends the query "lake victoria" to Wikipedia.

#### Re-using Recent Queries in Omni Mode

After the vomnibar is initially opened, a single `<Tab>` opens the suggestion list with a list of history items ordered by recency.  When queries are selected, the original query text is re-inserted into the vomnibar input, where it can be either resubmitted or edited.

#### Search Completion for Custom Search Engines

For some custom search engines, the vomnibar supports search completion.  Search completion is provided for all of the custom search-engine examples listed above (and a couple more).

(Completion engines are easy to write, see [here](https://github.com/philc/vimium/blob/master/background_scripts/completion_engines.coffee), and submissions of new completion engines are most welcome.)

#### Activating Custom Search Engines

As explained above, custom search engines can be activated by typing their keyword into the vomnibar.  However, custom search engines can also be bound to keyboard shortcuts.  Here's an example (based on the custom search-engine configuration, above).

In the "Custom key mappings" section of the options page, key mappings can be entered as follows...j

```
# Google custom searches
map ss Vomnibar.activate keyword=g
map sS Vomnibar.activateInNewTab keyword=g

# Wikipedia custom searches
map sw Vomnibar.activate keyword=w
map sW Vomnibar.activateInNewTab keyword=w

# Google "feeling lucky" custom searches
map sl Vomnibar.activate keyword=l
map sL Vomnibar.activateInNewTab keyword=l
```

With these bindings, `ss` opens the vomnibar for Google search, `sw` for Wikipedia search, and `sl` for a Google's *I'm feeling lucky* search.  All of these support completion.  The given keyword must be defined in the "Custom search engines" section of the options page.

## General Observation

When searching in the vomnibar, Vimium tries to find the best match amongst the suggestions available by matching the query text against history items, bookmarks, and so on.  A higher score is assigned to matches at the start of a word, and a higher score still is assigned to matches which are whole words.

This can be particularly useful with regard to bookmarks.  For example, when creating bookmarks, one can effectively create hot words by adding terms to the bookmark's title...

```
https://www.facebook.com/ - Facebook (FB)
https://twitter.com/ - Twitter (T)
https://github.com/philc/vimium - philc/vimium (GHV)
```

In this case, queries such as `fb`, `t` or `ghv` will achieve high scores in bookmark mode, and will rise to the top of the list of suggestion.