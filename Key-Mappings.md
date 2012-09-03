To use any one of these mappings, copy their list of `map` commands and and paste it to _Vimium Options_ -> _Advanced Options_ -> _Custom Key mappings_.

* [Emacs](#emacs)
* [Russian](#russian)

# <a id='emacs'></a>Emacs

Contributed by (@lorensr)[https://github.com/lorensr].

    map <c-n> scrollDown
    map <c-p> scrollUp
    map <c-b> scrollLeft
    map <c-f> scrollRight
    map <c-v> scrollFullPageDown
    map <a-v> scrollFullPageUp
    map <c-w> copyCurrentUrl
    map <a-w> copyCurrentUrl
    map <c-k> copyCurrentUrl
    map <c-s> enterFindMode
    map <c-x>o nextTab
    map <c-x>0 removeTab

Also these:

    map <a-<> scrollToTop
    map <a->> scrollToBottom

but this very well might not parse correctly. I didn't test them since they work by default in Chrome on a Mac.

# <a id='russian'></a>Russian Language Keyboards

Contributed by [@pletinsky](https://github.com/pletinsky).

    map  ? showHelp
    map  о scrollDown
    map  л scrollUp
    map  р scrollLeft
    map  д scrollRight
    map  пп scrollToTop
    map  П scrollToBottom
    map  яР scrollToLeft
    map  яД scrollToRight
    map  <с-у> scrollDown
    map  <с-н> scrollUp

    map  в scrollPageDown
    map  г scrollPageUp
    map  к reload
    map  пы toggleViewSource

    map  ш enterInsertMode

    map  Р goBack
    map  Д goForward
    map  пг goUp

    map  пш focusInput

    map  а     LinkHints.activateMode
    map  А     LinkHints.activateModeToOpenInNewTab
    map  <ф-а> LinkHints.activateModeWithQueue

    map  . enterFindMode
    map  т performFind
    map  Т performBackwardsFind

    map  хх goPrevious
    map  ъъ goNext

    map  нн copyCurrentUrl
    map  на LinkHints.activateModeToCopyLinkUrl

    map  з openCopiedUrlInCurrentTab
    map  З openCopiedUrlInNewTab

    map  Л nextTab
    map  О previousTab
    map  пе nextTab
    map  пЕ previousTab
    map  п0 firstTab
    map  п; lastTab

    map  е createTab
    map  ч removeTab
    map  Ч restoreTab

    map  щ Vomnibar.activate
    map  Щ Vomnibar.activateInNewTab

    map  Е Vomnibar.activateTabSelection

    map  и Vomnibar.activateBookmarks
    map  И Vomnibar.activateBookmarksInNewTab

    map  па nextFrame