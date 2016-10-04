# Next Steps
## Make it Easier to Add New Collection Types
Currently multiple different files have to be edited to add in support for new coin types.  It'd be great to build an API that encapsulates all that, so you can have one class file per coin type (and adding a new one consists of adding a new class type.)
## Ensure That All of the Various Coin Folders Can Be Tracked Via the App
Especially for the coin types added many versions back, the app doesn't provide a way to track fine grain variations in a coin set.  At the very least, ensure that we have all of the detail provided by the popular coin folders (since this is what collectors may be using to hold their collections.)
## Add Support For More Coin Types
## Add Support For Proof Coins ('S' Mint Marks)
## Redo the Coin Images
Android has changed a lot since the app first launched! As such, we should:
* Add in higher resolution images
* Consider getting rid of the '_25' images and using image processing instead (ensure scroll performance doesn't suffer too much)
* Name images based on the set that the coin belongs to (related to the API TODO above)
## Integrate with LeakCanary
## Do Better Unit Testing