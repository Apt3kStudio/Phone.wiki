# Feature Document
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


> ** 1.** Level 1 would be Low Vibration
> 2. Level 2 would be Medium
> 3. Level 3 would be heigh
***

# Features Specification

### Development and implementation Phases

**Phase 1**: Phone implementation.

**Phase 2**: Watch to Phone implementation


**Phase 3**: Web API implementation

**Development requirement**

**1. Android Project**

> a. Configured android project’s required permissions: Phase 1

**Xamarin shared project**

> b. Create listeners to handle the Watch request: phase 2

> c. Create an event model: phase 1 
>[Issue 46](https://github.com/Apt3kStudio/Phone/issues/46), [Issue 47](https://github.com/Apt3kStudio/Phone/issues/47)

> d. Create an event View Model phase 1

**Testing**

> e. On the Alert page create a button to test Vibrate feature: **phase 1**

> f. Add a click event to the button and defined the connection to the Event View Model:

**phase 1**

> g. The Event View Model should contain a function that calls the Xamarin essentials API’s

**vibrate feature: phase 1**

**Web API**

> h. Create an event table on the Web API project: phase 3

> i. Create an event controller: phase 3

> j. Create a getDefaultEvents : phase 3
