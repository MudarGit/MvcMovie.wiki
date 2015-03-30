1. Configuration gets called in the Startup class.

> The configuration, and the startup class code gets called as part of the application load. That happens before the first page can be displayed. We'll go through the startup code a bit later (including the second lab).

2.  Port:49461

3. The views and home methods
> Close. The views do get loaded as part of the page load. However, the methods that get called are all in the controller: Specifically, for these two pages, the HomeController gets used, and the About and Contact methods are the ones that are called.
