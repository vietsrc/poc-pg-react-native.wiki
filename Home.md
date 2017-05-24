Welcome to the poc-pg-react-native wiki!

Getting started steps:
https://facebook.github.io/react-native/docs/getting-started.html

2 important steps missing in FB guide
* Add a `local.settings` file to the `/android` folder. It must contain `sdk.dir=/path/to/android-sdk`
* before calling `react-native run-android`, you need to call `react-native start`

to run on device instead of emulator:
`adb reverse tcp:8081 tcp:8081`

to use `.env` config:
`react-native link react-native-config`