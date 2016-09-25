## Starting Off
To begin development with the Estimote SDK, the following must be already installed:
- XCode 7
- Estimote Account (See our Slack channel for username and password)
- iPhone (4s or newer)

## Download Estimote SDK
--> https://github.com/Estimote/iOS-SDK/archive/master.zip
- Unpack the zip file and navigate to the folder 'EstimoteSDK'
- Within that folder, drag 'EstimoteSDK.framework' to the project (to the project name in the left-hand sidebar)

## Add an Objective-C Bridging Header
1. Right-click on the project’s group in the project navigator, and choose “New File…”
2. Pick a “Header File” from the “iOS - Source” section, and save it as `ObjCBridge.h`
3. Add  `#import <EstimoteSDK/EstimoteSDK.h>` to the newly created file
4. Select your project in the navigator and go to “Build Settings.”
5. Search for "Objective-C Bridging Header" and set it to: `Project Name/ObjCBridge.h`

## Helpful Notes
This is all that is needed to get the Estimote SDK successfully imported to the project. For demos on how to actually use it in the code check out the Estimote Tutorial Page:
- http://developer.estimote.com/ibeacon/tutorial/part-1-setting-up/