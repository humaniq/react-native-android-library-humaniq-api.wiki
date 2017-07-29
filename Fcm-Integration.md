Welcome to the react-native-android-library-humaniq-api wiki!

# FCM integration
## Important! 
**Go to Android SDK Manager and install the latest version of below two libraries**

**- Google Play Services**

**- Google Repository**

And then follow this steps:
1. find file from this library in /android/google-services.json
2. import file **google-services.json** to react-native-project/android/app folder
3. put classpath  to /android/build.gradle in dependencies clause
````
 dependencies {
  'classpath 'com.google.gms:google-services:3.1.0'
 }
````

3. put apply to /android/app/build.gradle file **at the end of file**
### IMPORTANT NOT IN THE BEGINNING!!**
````
 apply plugin: 'com.google.gms.google-services'
````
4. Add this line in your app/build.gradle

   ` compile 'com.google.firebase:firebase-core:11.0.2'`

5. Declare two services in AndroidManifest.xml (/android/app/src/main/)
 in the <application/> tag
````
 <application>
    ` ...........`
  <service
        android:name="com.humaniq.apilib.fcm.HumaniqFirebaseMessagingService">
        <intent-filter>
            <action android:name="com.google.firebase.MESSAGING_EVENT"/>
        </intent-filter>
    </service>
    <service
        android:name="com.humaniq.apilib.fcm.HumaniqFirebaseInstanceIDService">
        <intent-filter>
            <action android:name="com.google.firebase.INSTANCE_ID_EVENT"/>
        </intent-filter>
    </service>
   ` ...........`
</application>
````


# How to use

1. import deviceEmmiter 

`import { DeviceEventEmitter } from 'react-native';`


2. and add listener to receive push

 ` // add listener to listen transactions status changes`
    `DeviceEventEmitter.addListener('EVENT_TRANSACTION_CHANGED', (event) => {`
     `console.warn(event.transaction);`
    `});`