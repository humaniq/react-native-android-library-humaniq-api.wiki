Welcome to the react-native-android-library-humaniq-api wiki!

## Overview

Library consists of modules. Each module implements specific rest-API request.

Modules:
> 1. [HumaniqToastApiLib](https://github.com/humaniq/react-native-android-library-humaniq-api/wiki/HumaniqToastApiLib)
> 2. [HumaniqProfileApiLib](https://github.com/humaniq/react-native-android-library-humaniq-api/wiki/HumaniqProfileApiLib)
> 3. [HumaniqDownloadFileLib](https://github.com/humaniq/react-native-android-library-humaniq-api/wiki/HumaniqDownloadFileLib)
> 4. [HumaniqContactsApiLib](https://github.com/humaniq/react-native-android-library-humaniq-api/wiki/HumaniqContactsApiLib)
> 5. [HumaniqBlockchainApiLib](https://github.com/humaniq/react-native-android-library-humaniq-api/wiki/HumaniqBlockchainApiLib)
> 6. [HumaniqTokenApiLib](https://github.com/humaniq/react-native-android-library-humaniq-api/wiki/HumaniqTokenApiLib)
> 7. [HumaniqPhotoValidation](https://github.com/humaniq/react-native-android-library-humaniq-api/wiki/HumaniqPhotoValidation)

## IMPORT library to react-native project
 1. 
if you have installed it before remove old one

``npm uninstall react-native-android-library-humaniq-api ``

Or just install it 

``npm install --save git+https://github.com/humaniq/react-native-android-library-humaniq-api.git``

**Important!** You need also integrate [FCM](https://github.com/humaniq/react-native-android-library-humaniq-api/wiki/Fcm-Integration)

 2. type command `react-native link`

 3. and change line  in `app/build.gradle`

`  compile project(':react-native-android-library-humaniq-api')`

 to

`  compile (project(':react-native-android-library-humaniq-api')) {exclude module: 'okhttp'}`
  
 4. add this in app/build.gradle to avoid heap exceptions in compile time

``android {``

``....``

``....``

+``dexOptions {``
    ``javaMaxHeapSize "4g"``
``}``

``}``

``...``

``....``

`dependencies {`

`...`
`}`
## Import Modules in your js files

****single module****

``import { HumaniqProfileApiLib } from 'react-native-android-library-humaniq-api';``

****multi-modules****

``import { HumaniqProfileApiLib, HumaniqTokenApiLib } from 'react-native-android-library-humaniq-api';``

