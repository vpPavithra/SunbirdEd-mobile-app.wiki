Welcome to the SunbirdEd-mobile-app wiki!

# **Steps to generate a bundle and testing**

In app/build.gradle file, 

> replace these code of line 247-248
versionCode cdvVersionCode ?: new BigInteger(""privateHelpers.extractIntFromManifest("versionCode"))
        applicationId privateHelpers.extractStringFromManifest("package") with
    
    versionCode 15   

### Generating bundle
> Path: cd ./platforms/android
    ./gradlew bundle

### Generating keystore
> Path: cd ../../
    keytool -genkey -v -keystore <keystore_name>.keystore -alias <keystore_alias_name> -keyalg RSA -keysize 2048 -validity 10000

    example: keytool -genkey -v -keystore sunbird12.keystore -alias abc12 -keyalg RSA -keysize 2048 -validity 10000

### open the app bundle folder path in terminal from you file browser and run the following command:
> Path: cd ./platforms/android/app/build/outputs/bundle/stagingRelease
    sudo chmod -R 777 app-staging-release.aab

#### For generating bundle .aab file
    sudo jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore <keystore_name>.keystore <bundle_file_path> <alias_keystore_name>

>

    example: sudo jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore sunbird12.keystore platforms/android/app/build/outputs/bundle/stagingRelease/app-staging-release.aab abc12

## Generating apk from bundle

` build-apk`
    
    java -jar <bundletool_path> build-apk --bundle=<release_bundle_aab_path> --output=<path_for_apk> --connected-devcie

>
    example: java -jar ./bundletool-all-1.11.2.jar build-apks --bundle=./platforms/android/app/build/outputs/bundle/stagingRelease/app-staging-release.aab --output=./out_bundle_archive_set.apks  --connected-device

` get-device-spec`
    
    java -jar <bundletool_path> get-device-spec --output=<path_for_specfile>

>
    example: java -jar ./bundletool-all-1.11.2.jar get-device-spec --output=./device-spec.json

` extract apks`
    
    java -jar <bundletool_path> extract-apks --apks=<apks_path> --output-dir=<output_dir_path> --device-spec=<device_spec_path>

>
    example: java -jar ./bundletool-all-1.11.2.jar extract-apks --apks=./out_bundle_archive_set.apks --output-dir=./staging_output --device-spec=./device-spec.json 
> 