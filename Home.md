#DOCS

***

**react-native-android-voice** is a React Native module for the Android platform. Its focus is on providing an easy way of incorporating the Speech-To-Text functionality in your apps.

## Version Documentation
- [v0.1.1](https://github.com/JoaoCnh/react-native-android-voice/wiki/v0.1.1)

#v0.2.0 - Coming soon

- [x] Error Handling
- [x] Custom Prompt
- [ ] Several Locales to choose from (I've implemented some already, still need to finish up)

##Example of what's to come

```javascript
...
var spokenText = await SpeechAndroid.startSpeech("Speak yo", SpeechAndroid.GERMAN);
...
```

This will automatically start recognizing and adjusting for the German Language.
On release I'll update these docs with every single Locale available.