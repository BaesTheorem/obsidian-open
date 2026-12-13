# obsidian-open

A one-page redirect from an https link to an `obsidian://open` link.

Google Calendar, Gmail and other web apps keep an `obsidian://` link in the text but do not make it clickable. They render only http and https links. This page gives you an https link that opens the note:

```
https://baestheorem.github.io/obsidian-open/#vault=MyVault&file=Folder%2FNote
```

The part after `#` is the query string of `obsidian://open`. The browser does not send the fragment to the server, so GitHub never sees the note path. The page builds only `obsidian://open` links, so it cannot be used to redirect to other sites.

If the browser blocks the automatic redirect, the page shows a link to click.
