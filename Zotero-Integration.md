PubViz can dynamically load a publication lists from Zotero (both personal library or group library are possible).

### Sync library to Zotero server
We will access the publication lists via the central Zotero server, so you need to sync your data from the webbrowser/standalone version.

### Create an API key
Login to [Zotero's web interface and create a new API key](https://www.zotero.org/settings/keys).
Use minimal permissions, e.g., `read-only` for a single group library.

### Build a download URL
Specify the requested publication list using [Zotero Web API](https://www.zotero.org/support/dev/web_api/v3/basics).

**Example** to request all items of a group library. 

`https://api.zotero.org/groups/<GGG>/items?v=3&key=<KKK>&format=bibtex` 

* You need to replace `<KKK>` with your API key (see above) and
* `<GGG>` with the groupid, which you can find out in the [Zotero web interface](https://www.zotero.org/groups/).

### Load from PubViz

Change the `filename` setting to the complete URL.

