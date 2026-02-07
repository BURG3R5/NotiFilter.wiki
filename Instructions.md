### Creating filters

1. Tap the ➕ icon.
2. Select a notification to base the filter on, or "Skip" if you wish to choose the package manually.
3. Use the text field to search for the app/package to target. You can search for the app name or the package string.
4. Choose which part of the notification you wish to target, and enter valid regex. This can be as simple as a plain keyword, or as complex as a full-fledged pattern. Refer to the [examples](https://github.com/BURG3R5/NotiFilter/wiki/Examples) and [tips](https://github.com/BURG3R5/NotiFilter/wiki/Tips) for more information.
5. Select an action to perform when the filter is matched against an incoming notification. The default is dismissal.
    * If you wish for a button to be pressed, enter another regex pattern to target a button to press.
    * If you wish them to collected into batches, choose the batch length.
6. Set a schedule for the filter to be active during. The default is all day, everyday.
    * This is especially important for the `DELAY` action: Whenever the filter becomes inactive, the delayed notifications will be released.

### Managing filters

1. Tap on a filter to expand it.
2. The four icons correspond to "toggle history", "toggle filter", "edit filter", and "delete filter".

### Configuring the app

Tap the ⚙ icon in the top left to head to app settings.