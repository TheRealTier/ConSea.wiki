# ABAP part
Installing the ABAP part is fairly straight forward, if you are used to [SAPLink](http://www.saplink.org). All ABAP development objects are available as a so-called nugget called "**NUGG_ZCONSEA.nugg**". Using SAPLink you just have to install the nugget (see [SAPLink user documentation](http://wiki.scn.sap.com/wiki/display/ABAP/SAPlink+User+Documentation) for any help concerning SAPLink).
In the nugget there are three packages that contain the development objects:

* **ZCONSEA**: main package with the default implementation and the starting transaction ZCONSEA.
* **ZCONSEA_ADT_PLUGIN**: additional objects for communication with the ADT plugin part, contained in the folder ["trunk"](https://github.com/TheRealTier/ConSea/tree/master/trunk) in the ConSea repository.
* **ZCONSEA_SHARED_OBJECT_DATASTRE**: additional objects for using a Shared Object to speed up the initial loading time.  
    _Hint:_ The use of this speed-up features requires a Shared Object that is not contained in the      nugget. It seems that there is currently no SAPlink plugin for Shared Objects so this object need to be created by hand.

# Eclipse plugin part
The ConSea ADT plugin can be found in this folder https://github.com/TheRealTier/ConSea/tree/master/bin/plugins.
Just copy it into the dropins folder of your Eclipse installation.

Also we offer a convenient way to install the plugin using our update site. Just select "Help -> Install new software..." and point to this site:

**http://therealtier.github.io/ConSea/eclipseUpdateSite/**

## Compatibility
The Eclispe plugin works with **Mars** and **Luna**.