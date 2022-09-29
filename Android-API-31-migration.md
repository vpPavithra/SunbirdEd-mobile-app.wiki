Welcome to the SunbirdEd-mobile-app wiki!
# Steps for API 31

In ./buildConfig/build.grade file

` defaultTargetSdkVersion=31`

    npm run ionic-build

***

Error on installing apk to device or emulator - 
    
`adb: failed to install stagingDebug-3.9.local.apk: Failure [INSTALL_PARSE_FAILED_MANIFEST_MALFORMED: Failed parse during installPackageLI: /data/app/vmdl1379858009.tmp/base.apk (at Binary XML file line #100): org.sunbird.app.MainActivity: Targeting S+ (version 31 and above) requires that an explicit value for android:exported be defined when intent filters are present]`

**Update config.xml with manifest changes**

    <edit-config file="AndroidManifest.xml" mode="merge" target="/manifest/application/activity[@android:name='MainActivity']"  
    xmlns:android="http://schemas.android.com/apk/res/android">
       <activity android:exported="true" />
    </edit-config>
 
`adb: failed to install stagingDebug-3.9.local.apk: Failure [INSTALL_PARSE_FAILED_MANIFEST_MALFORMED: Failed parse during installPackageLI: /data/app/vmdl770513788.tmp/base.apk (at Binary XML file line #485): com.gae.scaffolder.plugin.MyFirebaseMessagingService: Targeting S+ (version 31 and above) requires that an explicit value for android:exported be defined when intent filters are present]`
 
**Update config.xml with manifest changes**

    <edit-config file="AndroidManifest.xml" mode="merge"  
    target="/manifest/application/service[@android:name='com.gae.scaffolder.plugin.MyFirebaseMessagingService']" 
    xmlns:android="http://schemas.android.com/apk/res/android">
      <service android:exported="true" />
    </edit-config>
 
`adb: failed to install stagingDebug-3.9.local.apk: Failure [INSTALL_PARSE_FAILED_MANIFEST_MALFORMED: Failed parse during installPackageLI: /data/app/vmdl1316204774.tmp/base.apk (at Binary XML file line #544): org.sunbird.customtabs.CallbackActivity: Targeting S+ (version 31 and above) requires that an explicit value for android:exported be defined when intent filters are present]`
 
**Update config.xml with manifest changes**

    <edit-config file="AndroidManifest.xml" mode="merge" 
    target="/manifest/application/activity[@android:name='org.sunbird.customtabs.CallbackActivity']" 
    xmlns:android="http://schemas.android.com/apk/res/android">
            <activity android:exported="true" />
    </edit-config>

***

Again 

    npm run ionic-build

> Install generated apk ./platform/android/app/build/output/apk/staging/debug/stagingDebug-3.9.local.apk


#### _Note_: 

- If an error exits - Android Studio error “Installed build tools revision 31.0.0 is corrupted


[[https://stackoverflow.com/questions/68387270/android-studio-error-installed-build-tools-revision-31-0-0-is-corrupted]]
