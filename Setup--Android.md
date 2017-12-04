# Android setup

### Required plugins

According to [this guide from Vogella](http://www.vogella.com/tutorials/JenkinsAndroid/article.html)
* Gradle Plugin
* Git Plugin - if Git is used for the project sources
* Android Emulator Plugin - supports starting and unlocking an Android emulator and blocks the build until the emulator has started. Required for running tests

According to [this guide from DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-build-android-apps-with-jenkins)
* Gradle Plugin (not needed if using Ant)
* Git Plugin (if using Git)
* Android Emulator Plugin (if you want to use an emulator)