## IOS

**1.** 
* Package version on npm is still 1.2, so use the Github version that is now 1.7.1 and install with:

`yarn add niklaspollonen/react-native-video-processing` or
`yarn add shahen94/react-native-video-processing`

**2.** 
* Import files as in tutorial

`https://www.youtube.com/watch?v=HRjgeT6NQJM&feature=youtu.be`

**3.** 
* Make sure your Swift language is set to **4.2** (search for "Swift language version" in build settings) 

**4.** 
* Click on your project.
* Click on tab **Build Phases**. 
* In "**Link Binary With Libraries**". Press on "**+**" and then "**Add another**". 
* Add file project-folder/node_modules/react-native-video-processing/ios/GPUImage/framework/**GPUImage.xcodeproj**
* Press plus again and add **GPUImage.framework**
* Press on tab **General** on your project settings. 
* Find **Embedded Binaries** and press "**+**". Add **GPUImage.framework**.
* If GPUImage is already there, make sure it is embedding the library 

**5.**  Not sure if this is needed
* Choose tab **Build Settings** and change **Build options** -> **Always Embed Swift Standard Libraries** to **Yes**
* Right click you your project folder, **New File** -> **Swift File** -> Next
* Make sure your target is chosen and click on create. When it asks if you want to **create a new bridging header**, choose **Yes**. 

**If original shahen94/react-native-video-processing was used, (SDASDAVAssetExportSession error)**

* Remove RNVideoTrimmer/SDAVAssetExportSession.h and RNVideoTrimmer/SDAVAssetExportSession.h


**6.** Change Project -> Target -> General -> Deployment target to **12.2**.

## Android

**1.** Open up android/app/src/main/java/[...]/MainApplication.java

**2.** Add import com.shahenlibrary.RNVideoProcessingPackage; to the imports at the top of the file

**3.** Add new new RNVideoProcessingPackage() to the list returned by the getPackages() method

**4.**
* Append the following lines to android/settings.gradle:  
```
include ':react-native-video-processing'
project(':react-native-video-processing').projectDir = new File(rootProject.projectDir, '../node_modules/react-native-video-processing/android')
```

* Insert the following lines inside the dependencies block in android/app/build.gradle:  
```
compile project(':react-native-video-processing')
```



# For the original package, NOT NEEDED: 

## IOS
**1.** 
* Package version on npm is still 1.2, so use the Github version that is now 1.7.1 and install with:

`yarn add shahen94/react-native-video-processing`


**2.** 
* Link the library with react-native link:

`react-native link react-native-video-processing`


**3.** 
* Open your projects **Xcode project**. **Located** in the **IOS folder** of your project. 

* Click on **libraries -> RNVideoProcessing.xcodeproj**  
* In the tab **build settings**, search for "**Objective-c Bridging header**".  
* Change Objective-C Bridging Header to "**RNVideoProcessing/RNVideoProcessing-Bridging-Header.h**"  
* Go to Libraries/RNVideoProcessing.xcodeproj/RNVideoProcessing/RNVideoProcessing-Bridging-Header.h and add line:  
```
#import "RNVideoProcessing.h"
```

**4.** 
* Make sure your Swift language is set to **4.2** (search for "Swift language version" in build settings) 

**5.** 
* Click on your project.
* Click on tab **Build Phases**. 
* In "**Link Binary With Libraries**". Press on "**+**" and then "**Add another**". 
* Add file project-folder/node_modules/react-native-video-processing/ios/GPUImage/framework/**GPUImage.xcodeproj**
* Press plus again and add **GPUImage.framework**

**6.** 
* Press on tab **General** on your project settings. 
* Find **Embedded Binaries** and press "**+**". Add **GPUImage.framework**. 

**7.** 
* Choose tab **Build Settings** and change **Build options** -> **Always Embed Swift Standard Libraries** to **Yes**
* Right click you your project folder, **New File** -> **Swift File** -> Next
* Make sure your target is chosen and click on create. When it asks if you want to **create a new bridging header**, choose **Yes**. 

**OR**

* Add the same frameworks to your projects Linked Binaries that RNVideoProcessing.xcodeproj has 


**8.** Change Project -> Target -> General -> Deployment target to **12.2**.

**9.** **SDAVAssetExportSession.m** is in both react-native-transcoder and react-native-video-processing. If you are using both, **remove** SDAVAssetExportSession.m from Library Compiled Sources in react-native-video-processing.

## Android

**1.** Open up android/app/src/main/java/[...]/MainApplication.java

**2.** Add import com.shahenlibrary.RNVideoProcessingPackage; to the imports at the top of the file

**3.** Add new new RNVideoProcessingPackage() to the list returned by the getPackages() method

**4.**
* Append the following lines to android/settings.gradle:  
```
include ':react-native-video-processing'
project(':react-native-video-processing').projectDir = new File(rootProject.projectDir, '../node_modules/react-native-video-processing/android')
```

* Insert the following lines inside the dependencies block in android/app/build.gradle:  
```
compile project(':react-native-video-processing')
```
