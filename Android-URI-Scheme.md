## Overview

The Twitch for Android app can be launched externally. This page serves to document how to do so. For support or issue help, visit the [API Developers Group][] or [Github Issues][]

[API Developers Group]: https://groups.google.com/forum/?fromgroups#!forum/justintv-api-developers
[Github Issues]: /justintv/Twitch-API/issues

### URI Scheme
URLs starting with twitch:// or ttv:// will open up the Twitch for Android app, if the user has it installed. You can check if the Twitch for Android app is installed with something along the following lines:

    final String TwitchPackage = "tv.twitch.android.viewer";
    final boolean IsTwitchPackageInstalled = IsPackageInstalled(TwitchPackage);

    private boolean IsPackageInstalled(final String PackageUri) {
        final PackageManager pm = getPackageManager();
        boolean IsPackageInstalled = false;
        try {
            pm.getPackageInfo(PackageUri, PackageManager.GET_ACTIVITIES);
            IsPackageInstalled = true;
        } catch (PackageManager.NameNotFoundException e) {
            IsPackageInstalled = false;
        }
        return IsPackageInstalled;
    }

### Opening up the App
If the only thing you want to do is launch the app, you should use the following:

    twitch://open

### Live Streams
To open the app up to a live stream, specify the name in the URL, eg:

    twitch://stream/hebo