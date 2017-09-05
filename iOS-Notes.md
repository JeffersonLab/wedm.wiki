A few challenges arise when attempting to put control system screens on an iPhone (iOS):

1. iOS WebKit (Safari) does not support HTTP Basic Authentication over WebSockets

Bug Tracker: https://bugs.webkit.org/show_bug.cgi?id=80362

We want a simple login requirement to ensure only lab staff are viewing the control system screens.

The work around is to use a session to store an authentication token instead of relying on the HTTP Authorization header.  This is a pain in the neck if you just want to use simple HTTP Basic auth in the first place.  Form authentication with a session becomes more complicated - and leads to other bugs like these using Apache:   
https://bz.apache.org/bugzilla/show_bug.cgi?id=56098   
https://bz.apache.org/bugzilla/show_bug.cgi?id=61161    
https://bz.apache.org/bugzilla/show_bug.cgi?id=54280    

2. iOS WebKit (Safari) does not always trigger click events on touch

Bug Tracker: https://bugs.webkit.org/show_bug.cgi?id=153887

Note that this isn't a problem with Android or other touch environments.

The work around is to ensure that elements in the DOM that should allow click events have css rule "cursor: pointer" applied.  This is odd since a style dictates behavior and on a mobile touch device there isn't even a cursor visible.  We are attempting to mimic EDM, which never shows a pointer (hand) cursor so on devices in which a cursor does appear we would prefer that the cursor is the default.  Therefore the css rule should be applied exclusively to touch-only devices, which turns out to be tricky to detect.

3. Constant connecting and disconnecting is not timely

This is a problem with mobile in general in that there is a lot of connecting and disconnecting going on.  However, there seems to be a large delay cleaning up old connection which prevents a new connection from being created.  More investigation needed, but it seems you sometimes find yourself reloading the page to try to get the websocket to connect.

