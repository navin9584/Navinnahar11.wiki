for publishing app on playstore we require signed apk or aab for that we need alias keystore password

step to generate keystore file

1. run this command 
`keytool -genkeypair -v -keystore my-release-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000`

run from **C:\Program Files\Java\jdkx.x.x_x\bin**

2. Keytool will ask you

* Password

* First & last name

* Organizational unit

* Organization

* City or Locality

* State or Province

* Two-letter Country code

**Setting up Gradle variables:**

Step 1: Move the my-upload-key.keystore file under the android/app directory in the project folder.

Step 2: In the android/gradle.properties, add the following lines as shown below  (replace **** with the correct Keystore password, alias, and key password)

*  MYAPP_UPLOAD_STORE_FILE=my-upload-key.keystore
*  MYAPP_UPLOAD_KEY_ALIAS=my-key-alias
*  MYAPP_UPLOAD_STORE_PASSWORD=*****
* MYAPP_UPLOAD_KEY_PASSWORD=*****

Add signing configuration to the app’s Gradle configuration

Next, add the signing config in the following lines under android\app\build.gradle in your project folder:

` buildTypes {`
        `release {`
            `...`
            `signingConfig signingConfigs.release`
        `}`
    `}`