This page describes features in version 1.52+, not version 1.51.

## The Vomnibar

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

