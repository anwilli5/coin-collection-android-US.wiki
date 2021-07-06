## Coin Collection Overview
Coin Collection helps users interested in collecting a set of coins keep track of which coins they already have. This comes in handy if you are trying to collect the 50 U.S. State Quarters, for example, and want to check whether the quarter you just got back in change from the vending machine should be highly guarded until it can be placed in your collection.
The current version only supports U.S. currency, specifically:
* Lincoln Cents
* Jefferson Nickels
* Roosevelt Dimes
* Washington Quarters
* State Quarters, including D.C. and Territories
* National Park Quarters
* Kennedy Half-Dollars
* Eisenhower Dollars
* Susan B. Anthony Dollars
* Sacagawea/Native American Dollars
* Presidential Dollars
* Indian Head Cents
* Liberty Head Nickels
* Buffalo Nickels
* Barber Dimes
* Mercury Dimes
* Barber Quarters
* Standing Liberty Quarters
* Barber Half Dollars
* Walking Liberty Half Dollars
* Franklin Half Dollars
* Morgan Dollars
* Peace Dollars
* American Eagle Silver Dollars
* First Spouse Gold Coins
* American Innovation Dollars

This app is available for free on the [Google Play App Store](https://play.google.com/store/apps/details?id=com.spencerpages)

See the following for more details about using the app:
* [Using the App](https://github.com/anwilli5/coin-collection-android-US/wiki/Using-the-App)
* [Transferring Collections Between Devices](https://github.com/anwilli5/coin-collection-android-US/wiki/Transferring-Collections-Between-Devices)

## Release History
### v2.3.3 - 2/12/2018
* 2018 Penny, Nickel, Dime, Half Dollar, Silver Dollar
* 5 New National Parks Quarters
* New Native American Dollar
* Replacing 2017 Native American Dollar line art with coin image

### v2.3.1 - 3/18/2017
* First release after mostly decoupling the core code from the coin-specific code
* Fixed an issue where newline characters in the coin note field would break collection import/export.  Switched to using opencsv for importing/exporting, which should be much more robust than our simple implementation
* Changed some of the coin images to ones known to be licensed properly

### v2.3 - 1/20/2017
* Updating the app to include the 2017 coins
* Fixed an issue where having a comma in the coin note field would break collection import/export
* Fixed an issue with coin notes being jumbled when scrolling on some devices

### v2.2.2 - 10/3/2016
* Exporting/importing collections on devices running Android 6 and newer now works correctly

### v2.2.1 - 2/2/2016
* Adding in 2016 coins
* Collections can now be reordered
* Bug fix - Jefferson Nickel collections now start at the correct year (1938.)  (existing collections haven't been changed, though.)
* Bug fix - Import/Export won't break if you have a '/' in a collection name
* Several other minor bug fixes

### v2.1.1 - 1/26/2015
* Adding in 2015 coins

### v2.0.1 - 6/4/2014
* Save your collections to the SD Card and import them on a new phone
* Add notes, quantity, and grade to individual coins in a collection
* Navigate the app without using the 'Menu' button
* Minor bug fixes to address app reliability

### v1.6 - 2/2/2014
* Adding in 2014 coins (some coin images are currently unavailable, so using coin artwork for now)

### v1.5 - 4/17/2013
* Fixed a bug with Standing Liberty Quarters where the wrong images were being used
* Added in the Native American coin images (still waiting on the 2013 image to become available, though)
* Added support for:
    * Franklin Half Dollars
    * American Eagle Silver Dollars
    * Barber Quarters
    * Barber Half Dollars

### v1.4.1 - 10/19/2013
* v1.4 was built with a program to optimize the apps performance (proguard), but this appears to be causing issues with some users.

### v1.4 - 10/17/2013
* Adds 2013 coins to all (applicable) collections
* Minor bug fixes
* Added support for:
    * Liberty Head Nickels
    * Standing Liberty Quarters
    * Peace Dollars

### v1.3 - 10/22/2012
* Fixed issue with database closing resulting in a 'Force Close'
* The 'Create Collection' page now scrolls if it doesn't fit the screen
* Added support for:
    * Indian Head Cents
    * Buffalo Nickels
    * Barber Dimes
    * Walking Liberty Half Dollars
    * Morgan Dollars
    * First Spouse Gold Coins

### v1.2.1 - 3/20/2012
* Fixed an issue causing the "Opening Database" dialog to not go away

### v1.2 - 3/17/2012
* Locking mechanism for collections
* Fixed many bugs
* Added support for:
    * 2012 National Park Quarters
    * 2012 Presidentional Dollars
    * 2009 Lincoln Bicentennial Pennies (New collections only)
    * 2004/2005 Westward Journey Nickels (New collections only)

### v1.1 - 12/24/2011
* Added support for Mercury Dimes
* Fixed several issues with collection creation

### v1 - 10/27/2011
* Initial Release!