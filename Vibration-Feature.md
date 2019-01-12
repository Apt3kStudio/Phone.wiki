## Feature Document
One of the features of our application is to make the phone vibrate in order to find its location.

_The vibrate event should be handle using Xamarin essentials library._

[essentials/vibrate]:(https://docs.microsoft.com/en-us/xamarin/essentials/vibrate?context=xamarin%2Fxamarinforms&tabs=android)

**The watch to phone vibrates event is divided into 2 different approaches.**
1. Over the Internet
2. Over Bluetooth
2. NFC

**Over the Internet**
The wearable application will initiate the vibrate event by sending a command to the phone via the
internet. The phone will then use this command to initiate a predefined event.

**Versions**

**v1.0** : `Make the phone Vibrate`

**v2.0** : `Add 3 Vibration Levels`


> 1. Level 1 would be Low Vibration
> 2. Level 2 would be Medium
> 3. Level 3 would be heigh
***

Features Specification
