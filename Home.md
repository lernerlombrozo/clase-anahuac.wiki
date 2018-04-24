# Mac setup

Before following the instructions below, please be sure to **install XCode** from the Apple App Store and **install Android Studio** from https://developer.android.com/studio/index.html.

If you find anything missing from this page please add it, or email lernerlombrozo@gmail.mx to let him know.

## Git

* Install `git` by running `brew install git` (if you don't have `git` already)

## Node and NPM

* Install `node` from https://nodejs.org/ (choose version 8)
* This will also install NPM (Node Package Manager)


## Angular CLI

* Install `angular/cli` by running `npm install -g @angular/cli`(if you don't have `angular/cli` already)

## Ionic and cordova

*Install `ionic` and `cordova` by running `npm install -g ionic cordova`(if you don't have `ionic` and `cordova` already)

## Fitpass Frontend Ionic project
* Make a "app-v2" folder on your laptop: `mkdir app-v2`; `cd fitpass`
* Run `git clone https://fitpassdev@bitbucket.org/fitpass_dev/app-v2.git`
* Install the node packages by running `npm install`
* Restore platforms and plugins by running `https://fitpassdev@bitbucket.org/fitpass_dev/app-v2.git`

## Run app on computer localhost
* `ionic serve`

## Run app on iphone
* generate ios platform by running `ionic cordova platform add ios` (if you don't have platform ios already)
* open `app-v2/platforms/ios/app-v2.xcworkspace` in Xcode
### First build
* select development team
* select device or emulator 
* hit run button

### Subsequent builds
* run `ionic cordova run ios`

## Run app on android
* generate ios platform by running `ionic cordova platform add android` (if you don't have platform android already)
* run `ionic cordova run android`