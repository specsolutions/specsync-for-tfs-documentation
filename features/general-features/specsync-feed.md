# SpecSync Feed

SpecSync displays short notices in its output, such as security warnings, information about known issues of Azure DevOps, new versions and tips. These notices are published by Spec Solutions in the *SpecSync Feed*.

## What is downloaded

When SpecSync runs, it downloads the feed file at most once every 4 hours from

`https://content.specsolutions.eu/specsync/feed/v2/specsync-feed.json`

The download is a plain HTTPS GET request. **SpecSync does not send any data** about you, your project or your license with this request (as with any download, the web server receives the IP address of the request). See the [Privacy Notice for SpecSync](https://content.specsolutions.eu/specsync/SpecSync-Privacy-Notice.pdf) for details. The decision about which notice is displayed (for example only for a particular SpecSync version) is made locally by SpecSync.

The feed file is digitally signed by Spec Solutions. SpecSync verifies the signature and ignores the file if it is not signed with the Spec Solutions feed key or if it was modified. The verified file is cached in the local application data folder of the user (`%LOCALAPPDATA%\SpecSync` on Windows) and verified again whenever it is used.

If the file cannot be downloaded or verified, SpecSync continues without it. The feed never causes a synchronization to fail and never changes the exit code of SpecSync.

## Displayed notices

The notices are displayed at the end of the SpecSync output. There are three kinds:

* **Warnings**, e.g. security notices or known issues of the remote server. These are always displayed.
* **Info** messages, e.g. new versions and features.
* **Hints** about features and settings that might help you.

Each notice is displayed on a single line, followed by its ID, e.g. `(F0100)`.

To hide the info and hint messages, set the `toolSettings/feedMessages` setting to `warningsOnly`, either in the SpecSync configuration file or in the [user-specific configuration file](hierarchical-configuration-files.md). See the [`toolSettings` configuration reference](../../reference/configuration/configuration-toolsettings.md) for details.

```javascript
{
  "toolSettings": {
    "feedMessages": "warningsOnly"
  }
}
```

## Disabling the feed

There is no setting to turn off the download, because the feed is also used for security warnings. If you do not want SpecSync to download the feed (e.g. in an isolated network), block the URL `https://content.specsolutions.eu/specsync/feed/v2/specsync-feed.json` in your firewall or proxy. SpecSync then continues without the feed.
