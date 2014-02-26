## Use the library with Android Application project
### Add these lines to the project's `build.gradle` file.

```groovy
repositories {
    maven {
        url 'https://github.com/kshoji/USB-MIDI-Driver/raw/master/MIDIDriver/snapshots'
    }
    mavenCentral()
}

dependencies {
    compile 'jp.kshoji:midi-driver:0.0.1-SNAPSHOT:@aar'
}
```

## Develop the library
### Clone the project

- Open terminal, and execute `git clone https://github.com/kshoji/USB-MIDI-Driver`.
- Wait a moment for downloading. Then, you can see the `USB-MIDI-Driver` directory.
- Select Android Studio's `Import Project...` menu, and choose the `USB-MIDI-Driver` directory.

### Execute gradle manually

You can manually execute gradle build from terminal. <br/>
Like this:

- `./gradlew assembleDebug` at `USB-MIDI-Driver` directory
    - This makes building MIDIDriverSample.apk
