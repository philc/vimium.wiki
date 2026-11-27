How To
----
To search, first press `/` then the search expression followed by `<Enter>`. You can alternate between the matches by typing `n` to go forward and `<Shift-n>` to go back.

Tips
----
* Find queries are persistent and scoped to a tab -- if you search for 'test' in a tab and later return to it, pressing `n` will search for the next instance of 'test' on the page.
* Find queries have a history.  Use `<Up>` and `<Down>` to re-use previous queries.

Case-sensitivity and RegExps
----------------------------
* Find mode uses _smartcase_ -- it defaults to a case-insensitive search if you use only lower-case characters, but switches to case-sensitive mode upon detecting upper-case letters. Hence `/test` is case-insensitive, and `/Test` is case-sensitive.
* As in Vim, `\c` anywhere in the query makes the search ignore case, and `\C` makes it match case. Hence `/test\C` matches only 'test', and `/Test\c` also matches 'test' and 'TEST'.
* The `\r` escape sequence ensures that the search string gets treated like a Javascript regular expression, so `/t.st\r` matches 'test', 'tast', 'tost', etc.
  * You can find a guide on how to use JavaScript RegExp [here](https://www.w3schools.com/jsref/jsref_obj_regexp.asp).
  * You can omit `\r` after enabling Vimium Option “Treat find queries as JavaScript regular expressions”.
* Case-sensitivity behaves the same way for regular expressions -- `/t.st\r` will match 'TosT', but `/t.st\r\C` will only match 'tast', 'tost', etc.
* ~~Blackslashes themselves can be escaped, so `/test\\` will match 'test\\'~~.

