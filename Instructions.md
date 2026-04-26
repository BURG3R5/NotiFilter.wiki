### Creating filters

1. Tap the ➕ icon.
2. Select a notification to base the filter on, or "Skip" if you wish to choose the package manually.
3. Use the text field to search for the app/package to target. You can search for the app name or the package string.
4. Choose which part of the notification you wish to target, and enter valid regex, or generate from the notification data. This can be as simple as a plain keyword, or as complex as a full-fledged pattern. Refer to the [examples](https://github.com/BURG3R5/NotiFilter/wiki/Examples) and [tips](https://github.com/BURG3R5/NotiFilter/wiki/Tips) for more information.
5. Select an action to perform when the filter is matched against an incoming notification. The default is dismissal.
    * Some actions require additional permissions.
    * Some actions require additional inputs.
6. Choose whether or not the caught notifications should be displayed in (a) the in-app history and (b) the home-screen widget.
7. Set a schedule for the filter to be active during. The default is all day, everyday.
    * This is especially important for the `DELAY` action: Whenever the filter becomes inactive, the delayed notifications will be released.

### Managing filters

1. Tap on a filter to expand it.
2. The four icons correspond to "reorder filters", "toggle history", "toggle filter", "edit filter", and "delete filter".
    * Reorder filters: Use this to adjust your filters' priorities. Once in "reordering mode", use the arrow buttons to move filters, and tap ✔ when done. Only the 'top' filter matching a notification will be executed. The default priorities match the creation order.

### Configuring the app

Tap the ⚙ icon in the top-right to head to app settings.