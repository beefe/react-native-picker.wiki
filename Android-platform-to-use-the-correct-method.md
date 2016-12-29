#### Step 1

```shell
$ git clone https://github.com/beefe/react-native-picker.git
```

* Correct screenshot

<img width="645" alt="1" src="https://cloud.githubusercontent.com/assets/3015681/21541096/e44a5a54-cdee-11e6-9f55-d7bd72ab7574.png">


#### Step 2

```shell
$ cd react-native-picker/example/PickerTest/android
```

* Correct screenshot

<img width="566" alt="2" src="https://cloud.githubusercontent.com/assets/3015681/21541431/3749c10c-cdf1-11e6-9c4f-afb4a04f29ee.png">


#### Step 3

```shell
$ npm install
```

* Correct screenshot

<img width="641" alt="3" src="https://cloud.githubusercontent.com/assets/3015681/21541269/f4a940da-cdef-11e6-9145-12093c5fad83.png">


#### Step 4

```shell
$ react-native link react-native-picker
```
and
```shell
$ react-native run-android
```

* Correct screenshot

<img width="1212" alt="4" src="https://cloud.githubusercontent.com/assets/3015681/21541097/e44ab4ae-cdee-11e6-825b-a6e6e28bf26f.png">

**Be sure to be there:**
```shell
rnpm-install info Android module react-native-picker is already linked
rnpm-install info iOS module react-native-picker is already linked
```
**The corresponding changes in the file :**

* android/settings.gradle

```gradle
include ':react-native-picker'
project(':react-native-picker').projectDir = new File(rootProject.projectDir, '../node_modules/react-native-picker/android')
```

* android/app/build.gradle

```gradle
compile project(':react-native-picker')
```

* android/src/main/java/com.xx/MainApplication.java

```java
import com.beefe.picker.PickerViewPackage;

private final ReactNativeHost mReactNativeHost = new ReactNativeHost(this) {
        @Override
        protected List<ReactPackage> getPackages() {
            return Arrays.<ReactPackage>asList(
                new MainReactPackage(),
                new PickerViewPackage()          // Added there
            );
        }
    };
```

### Running screenshots
<img width="411" alt="5" src="https://cloud.githubusercontent.com/assets/3015681/21541695/5ef13b48-cdf3-11e6-8f8c-e10e5983df4b.png">

### Version Info
* react-native-picker: github:beefe/react-native-picker(current: v4.0.14)
* react-native: v0.32.0