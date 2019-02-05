## [2.14.1](https://github.com/watson-developer-cloud/unity-sdk/compare/v2.14.0...v2.14.1) (2019-02-04)


### Bug Fixes

* **RESTConnector:** Properly parse version from operating system info ([bc80525](https://github.com/watson-developer-cloud/unity-sdk/commit/bc80525))





# [2.14.0](https://github.com/watson-developer-cloud/unity-sdk/compare/v2.13.2...v2.14.0) (2019-02-02)


### Features

* **All Services:** Enabled loading credentials from an external ibm-credentials.env file ([b56bacb](https://github.com/watson-developer-cloud/unity-sdk/commit/b56bacb))





## [2.13.2](https://github.com/watson-developer-cloud/unity-sdk/compare/v2.13.1...v2.13.2) (2019-01-21)


### Bug Fixes

* **bumpversion:** Install semantic release plugins ([ae8ca3a](https://github.com/watson-developer-cloud/unity-sdk/commit/ae8ca3a))
* **bumpversion:** Revised release config ([42a807c](https://github.com/watson-developer-cloud/unity-sdk/commit/42a807c))





## [2.13.1](https://github.com/watson-developer-cloud/unity-sdk/compare/v2.13.0...v2.13.1) (2019-01-21)


### Bug Fixes

* **bumpversion:** Added --allow-dirty to the call to bumpversion ([5a5f7d3](https://github.com/watson-developer-cloud/unity-sdk/commit/5a5f7d3))





# [2.13.0](https://github.com/watson-developer-cloud/unity-sdk/compare/v2.12.0...v2.13.0) (2019-01-18)


### Bug Fixes

* **Assistant V1:** Moved disabled field from CreateDialogNode to DialogNode ([69d497f](https://github.com/watson-developer-cloud/unity-sdk/commit/69d497f))
* **assistant v2:** Added missing response headers to customData ([fd321e2](https://github.com/watson-developer-cloud/unity-sdk/commit/fd321e2))
* **RESTConnector:** Added ifdef for certificate handler operations ([39509da](https://github.com/watson-developer-cloud/unity-sdk/commit/39509da))


### Features

* Disabled warnings in example files ([7761aa0](https://github.com/watson-developer-cloud/unity-sdk/commit/7761aa0))
* **Assistant V1:** Added missing `disabled` field to `CreateDialogNode` ([20f80ac](https://github.com/watson-developer-cloud/unity-sdk/commit/20f80ac))
* **Assistant V2:** Added missing `UserDefined` field to `MessageOutput` ([cad2c7b](https://github.com/watson-developer-cloud/unity-sdk/commit/cad2c7b))
* **discovery v1:** Added support for gateway methods ([53a22ed](https://github.com/watson-developer-cloud/unity-sdk/commit/53a22ed))
* **discovery v1:** Added support for stopwords ([562b245](https://github.com/watson-developer-cloud/unity-sdk/commit/562b245))
* **speech to text v1:** Added Grammars support ([3bf6924](https://github.com/watson-developer-cloud/unity-sdk/commit/3bf6924))
* **SpeechToText Examples:** Refactored WWW to UnityWebRequest ([41364cb](https://github.com/watson-developer-cloud/unity-sdk/commit/41364cb))
* **Text to Speech:** Revised service to use the default US South URL if none is supplied ([96c1e4b](https://github.com/watson-developer-cloud/unity-sdk/commit/96c1e4b))
* **visual recognition v3:** Added support for label language in DetectFaces ([bf89c0a](https://github.com/watson-developer-cloud/unity-sdk/commit/bf89c0a))


# [2.12.0](https://github.com/watson-developer-cloud/unity-sdk/compare/v2.11.0...v2.12.0) (2018-12-08)


### Bug Fixes

* **AssistantV2:** Fixed serialization of MessageRequest data ([e2c95de](https://github.com/watson-developer-cloud/unity-sdk/commit/e2c95de))
* **Credentials:** Fix copy/paste error ([22f480b](https://github.com/watson-developer-cloud/unity-sdk/commit/22f480b))
* **Natural Language Understanding:** Added EntitiesOptionsConverter so we don't send null data to the service ([5388443](https://github.com/watson-developer-cloud/unity-sdk/commit/5388443))
* **RESTConnector:** Send bool query params as lowercase, fixes [#463](https://github.com/watson-developer-cloud/unity-sdk/issues/463) ([1e6d379](https://github.com/watson-developer-cloud/unity-sdk/commit/1e6d379))
* **WorkspaceExport:** Status is deserialized as a string rather than an enum. ([971cfc3](https://github.com/watson-developer-cloud/unity-sdk/commit/971cfc3))


### Features

* **AssistantV2:** Added converter to MessageInput ([ac6c934](https://github.com/watson-developer-cloud/unity-sdk/commit/ac6c934))
* **AssistantV2:** Added converter to MessageInputOptions ([60022b6](https://github.com/watson-developer-cloud/unity-sdk/commit/60022b6))
* **AssistantV2:** Added null checks for required parameters ([3677b5d](https://github.com/watson-developer-cloud/unity-sdk/commit/3677b5d))
* **Compare and Comply:** Generated Compare and Comply and wrote tests ([6c5f3fd](https://github.com/watson-developer-cloud/unity-sdk/commit/6c5f3fd))
* **Discovery:** Updated data models for Discovery NLU integration and RetreivalDetails ([bc79b4e](https://github.com/watson-developer-cloud/unity-sdk/commit/bc79b4e))
* **Example Streaming Split Samples:** Added option to change recognize model ([13db5f7](https://github.com/watson-developer-cloud/unity-sdk/commit/13db5f7))
* **Examples:** Removed CF authentication and IamUrl from the service examples. ([817f3ba](https://github.com/watson-developer-cloud/unity-sdk/commit/817f3ba))
* **Language Translator V2:** Removed Language Translator V2 ([1771a6d](https://github.com/watson-developer-cloud/unity-sdk/commit/1771a6d))
* **Natural Language Understanding:** Added missing properties, made some properties nullable ([01d59fa](https://github.com/watson-developer-cloud/unity-sdk/commit/01d59fa))
* **Natural Language Understanding:** Updated data models for KeywordsResult, CategoriesOptions and CustomModel ([97220df](https://github.com/watson-developer-cloud/unity-sdk/commit/97220df))
* **Proxy:** Enabled proxy on Unity 2018.11 or earlier if DisableSslVerification is set to true ([dd06836](https://github.com/watson-developer-cloud/unity-sdk/commit/dd06836))
* **SSL:** Added option to disable SSL verification ([17eaca2](https://github.com/watson-developer-cloud/unity-sdk/commit/17eaca2))
* **WSConnector:** Added support for Tokyo streaming endpoint. Corrected Frankfurt endpoint. ([cb4c17d](https://github.com/watson-developer-cloud/unity-sdk/commit/cb4c17d))





# [2.11.0](https://github.com/watson-developer-cloud/unity-sdk/compare/v2.10.0...v2.11.0) (2018-11-01)


### Features

* **Discovery:** Added tokenization methods ([5ed6886](https://github.com/watson-developer-cloud/unity-sdk/commit/5ed6886))
* **Speech to Text:** Added LanguageCustomizationId, deprecated CustomizationId ([6af8c69](https://github.com/watson-developer-cloud/unity-sdk/commit/6af8c69))
* **WidgetData:** Remove unused Widget data types ([375a4c0](https://github.com/watson-developer-cloud/unity-sdk/commit/375a4c0))


# [2.10.0](https://github.com/watson-developer-cloud/unity-sdk/compare/v2.9.0...v2.10.0) (2018-10-10)


### Features

* **Conversation:** Deprecated Conversation service ([a63118c](https://github.com/watson-developer-cloud/unity-sdk/commit/a63118c))
* **Discovery:** Updated Discovery Query and FederatedQuery to use POST endpoint, updated Environment data model ([917fdd4](https://github.com/watson-developer-cloud/unity-sdk/commit/917fdd4))
* **Visual Recognition:** Deprecated legacy apikey ([3de47a6](https://github.com/watson-developer-cloud/unity-sdk/commit/3de47a6))

# [2.9.0](https://github.com/watson-developer-cloud/unity-sdk/compare/v2.8.0...v2.9.0) (2018-09-22)


### Features

* **Assistant V2:** Generated Assistant V2 and applied manual changes ([75b97d2](https://github.com/watson-developer-cloud/unity-sdk/commit/75b97d2))

# [2.8.0](https://github.com/watson-developer-cloud/unity-sdk/compare/v2.7.0...v2.8.0) (2018-09-13)


### Bug Fixes

* **WSConnector:** Always use TLS 1.0 endpoint if users are not on .NET 4.6. ([7bc5dbf](https://github.com/watson-developer-cloud/unity-sdk/commit/7bc5dbf))
* **WSConnector:** Do not change the endpoint to TLS 1.2 if explicitly set to TLS 1.0. ([34a1a43](https://github.com/watson-developer-cloud/unity-sdk/commit/34a1a43))
* **WSConnector:** Do not use TLS 1.2 or TLS 1.1 if we are not using .NET 4.x ([93b56eb](https://github.com/watson-developer-cloud/unity-sdk/commit/93b56eb))
* **WSConnector:** Removed http case for changing URLs, added pass through for unhandled URLs, Added warning to use US South instance or .NET 4.6 ([95f2f5a](https://github.com/watson-developer-cloud/unity-sdk/commit/95f2f5a))


### Features

* **Actions:** Add Actions to MessageResponse and OutputData ([0010ab5](https://github.com/watson-developer-cloud/unity-sdk/commit/0010ab5))
* **ICP:** Allow basic auth when authenticating using apikey:icp-<apikey>, use basicauth if authenticating with tokenoptions with an icp-<apikey> ([700e198](https://github.com/watson-developer-cloud/unity-sdk/commit/700e198))

## Version 2.7.0
_2018-08-16_
* New: Support for `Events` and `Feedback` in Discovery.
* New: Query methods in Discovery.

## Version 2.6.0
_2018-08-07_
* New: Support for `disambiguation` and `mentions` in Assistant.

## Version 2.5.0
_2018-07-12_
* New: Support for Discovery Credentials operations.
* New: Rename the SDK to IBM Watson SDK for Unity.

## Version 2.4.1
_2018-06-28_
* Fixed: Removed unnecessary UnityEditor dependencies, wrapped others in ifdefs ([#405](https://github.com/watson-developer-cloud/unity-sdk/pull/405)).
* Fixed: Updated ToneAnalyzer service data models ([#409](https://github.com/watson-developer-cloud/unity-sdk/pull/409)).
* Fixed: Updated Speech to Text streaming endpoints for other regions ([#410](https://github.com/watson-developer-cloud/unity-sdk/pull/410)).
* New: Added Language Translator v2 deprecation notice ([#411](https://github.com/watson-developer-cloud/unity-sdk/pull/411)).

## Version 2.4.0
_2018-06-12_
* New: Language Translator v3 support.
* New: IAM support in examples.

## Version 2.3.0
_2018-05-31_
* New: IAM support in Visual Recognition.
* Fixed: Use non-region specific url for IamUrl.
* Fixed: Authenticating with apikey sets the service url to `gateway-a`.
* New: Abstract `DeleteUserData()` for Speech to Text and Text to Speech.

## Version 2.2.3
_2018-05-21_
* New: Abstract `DeleteUserData()` for Assistant, Conversation and Discovery ([#387](https://github.com/watson-developer-cloud/unity-sdk/pull/387)).
* Fixed: Replaced `ToUnixTimeInSeconds()` with dotnet 3.5 equivalent ([#382](https://github.com/watson-developer-cloud/unity-sdk/issues/382), [#386](https://github.com/watson-developer-cloud/unity-sdk/pull/386)).
* New: Get credentials for testing from internal github repo ([#4333](https://github.ibm.com/Watson/developer-experience/issues/4333), [#364](https://github.com/watson-developer-cloud/unity-sdk/pull/364)).
* New: Warn user to `InstallDefaultReactors()` ([#328](https://github.com/watson-developer-cloud/unity-sdk/issues/328), [#380](https://github.com/watson-developer-cloud/unity-sdk/pull/380)).
* New: Revised WSConnector for TLS 1.2 support in upcoming Unity release ([#4230](https://github.ibm.com/Watson/developer-experience/issues/4230), [#379](https://github.com/watson-developer-cloud/unity-sdk/pull/379)).
* New: Added support for IAM authentication ([#4291](https://github.ibm.com/Watson/developer-experience/issues/4291), [#377](https://github.com/watson-developer-cloud/unity-sdk/pull/377)).

## Version 2.2.2
_2018-04-16_
* New: Send custom request headers and access response headers via `customData` object ([#4310](https://github.ibm.com/Watson/developer-experience/issues/4310), [#362](https://github.com/watson-developer-cloud/unity-sdk/pull/362)).
* New: Updated namespace for `WebSocket-Sharp` to avoid collisions with other plugins ([#334](https://github.com/watson-developer-cloud/unity-sdk/issues/334), [#362](https://github.com/watson-developer-cloud/unity-sdk/pull/362)).
* Fixed: Unresolved errors hidden by `#ifdef` ([#368](https://github.com/watson-developer-cloud/unity-sdk/issues/368), [#369](https://github.com/watson-developer-cloud/unity-sdk/pull/369))

## Version 2.2.1
* Fixed: Serialization/Deserialization of generic object in the `assistant` service([#361](https://github.com/watson-developer-cloud/unity-sdk/issues/361), [#363](https://github.com/watson-developer-cloud/unity-sdk/pull/363)).

## Version 2.2.0
_2018-04-09_
* New: Updated Visual Recognition with Core ML support ([#4182](https://zenhub.innovate.ibm.com/app/workspace/o/watson/developer-experience/issues/4182), [#357](https://github.com/watson-developer-cloud/unity-sdk/pull/357)).
* New: Abstract Classify Collections operation in Natural Language Classifier ([#4223](https://github.ibm.com/Watson/developer-experience/issues/4223), [#355](https://github.com/watson-developer-cloud/unity-sdk/pull/355))
* Removed: Tradeoff Analytics ([#352](https://github.com/watson-developer-cloud/unity-sdk/pull/352))
* Removed: Retrieve and Rank ([#352](https://github.com/watson-developer-cloud/unity-sdk/pull/352))
* Removed: Document Conversion ([#352](https://github.com/watson-developer-cloud/unity-sdk/pull/352))
* Removed: Alchemy API ([#350](https://github.com/watson-developer-cloud/unity-sdk/pull/350))
* Fixed: Added `result_index` to Speech to Text response ([#347](https://github.com/watson-developer-cloud/unity-sdk/issues/347), [#349](https://github.com/watson-developer-cloud/unity-sdk/pull/349))
* Enhanced: Made credentials, url and versionDates accessible in the inspector in all examples ([#342](https://github.com/watson-developer-cloud/unity-sdk/issues/342), [#351](https://github.com/watson-developer-cloud/unity-sdk/pull/351))
* Fixed: Created new branch for asset store releases with better documentation ([#341](https://github.com/watson-developer-cloud/unity-sdk/issues/341), [asset-store-release](https://github.com/watson-developer-cloud/unity-sdk/tree/asset-store-release)) and list of files to remove from an asset store release ([Wiki](https://github.com/watson-developer-cloud/unity-sdk/wiki/Asset-Store-Release))
* Fixed: Platform specific compilation for Unity Web Request ([#335](https://github.com/watson-developer-cloud/unity-sdk/issues/335), [#346](https://github.com/watson-developer-cloud/unity-sdk/pull/346))
* Fixed: Speech to Text - Do not send keywords if they are not provided ([#336](https://github.com/watson-developer-cloud/unity-sdk/issues/336), [#340](https://github.com/watson-developer-cloud/unity-sdk/pull/340)).

## Version 2.1.0
_2018-03-16_
* New: Abstract Watson Assistant service.
* New: External credentials in integration tests.
* New: Documentation on publishing a release.
* Fixed: Visual Recognition Classify method sends byte[] data in form data instead of body data.
* Fixed: Redirect Speech to Text streaming requests to TLS 1.0 streaming endpoint.
* Deprecated: Document Conversion - Please use Discovery.
* Removed: Language Translation - Please use Langauge Translator.

## Version 2.0.0
_2017-11-20_ MAJOR RELEASE, BREAKING CHANGES
* New: Implemented error callbacks in each call
* New: Implemented generic type success callbacks
* New: Implemented `Dictionary<string, object>` to hold custom data for each call
* New: Support for `Hololens`
* New: Abstracted custom acoustic models for `SpeechToText`
* New: Addition of streaming example where the sample is split up to improve latency
* New: Transition to dll for `WebSocketSharp`
* New: Added support for decoding unicode characters in `TextToSpeech`
* Fixed: Transition `Delete` methods to `UnityWebRequest`
* Fixed: Improvements to `SpeechToText` streaming
* Fixed: `SpeechToText` streaming parameters
* Fixed: Improvements to `ExampleStreaming`
* Fixed: `SpeechToText` custom corpus
* Fixed: Allow empty string to be sent when invoking `Message` from the `Conversation` service
* Fixed: Standardized `Debug.Log` output throughout SDK
* Fixed: Fix all integration tests

## Version 1.0.0
_2017-08-31_ MAJOR RELEASE, BREAKING CHANGES

* New: Abstracted `Natural Language Understanding` service.
* New: Removed higher level `Widget` architecture - Will create a separate package to add in this functionality.
* New: Removed dependency on `config.json` file for credentials.
* New: Removed the `Configuration Editor`.
* New: Removed the `Natural Language Classifier Editor`.
* New: Added `KeywordSpotting` functionality to `Speech to Text`.
* New: Support authentication tokens.
* New: Remove `Touchscript` and `Watson Camera` scripts.
* New: Revised all services to directly take credentials.
* New: Data models to support credentials through `VCAP_SERVICES`.
* Fixed: Updated examples, tests and ReadMe.md files.
* Fixed: Updated 3rd party plugins.
* Fixed: Removed deprecated services.


## Version 0.13.0
_2017-01-25_

* New: Abstracted `Discovery` service.
* Fix: Updated TouchScript plugin.
* New: Updated builds to use Unity 5.5.
* Fix: TextToSpeech Widget now has multi output.
* Fix: Added custom scenes in build editor.

## Version 0.13.0
_2016-12-02_

* Fix: Increased conversation version.
* Fix: Fixed infinite loop in Conversation service example.

## Version 0.12.0
_2016-11-04_

* New: Added streaming `SpeechToText` example.
* New: Abstraction for `Personality Insights V3`

## Version 0.11.0
_2016-10-27_

* New: Abstracted `Speech to Text` customization methods.

## Version 0.10.0
_2016-09-23_

* New: Added `similarity search` to the `Visual Recognition` service.
* Fix: `Touch Widget` improvements.
* Fix: Disabled 3rd Party plugin warnings.
* Fix: Removed `Conversation` Message overload method that takes only input and conversationID.
* Fix: Rewrote `Conversation` example script to show how to create MessageRequest object.

## Version 0.9.0
_2016-08-26_

* Deprecated: Retired `Dialog` service.
* Fix: `ExampleLanguageTranslation` now is using `LanguageTranslator` before `LanguageTranslation` service goes live.
* Fix: Abstracted custom voice model methods in `Text to Speech` service.
* Fix: Error when pasting credentials from the new IBM Cloud site into the `Config Editor`.
* New: Added `CameraWidget` and `CameraDisplayWidget` to get video from device camera.
* New: Added test scene for using the device camera with the `Visual Recognition` service.

## Version 0.8.0
_2016-08-12_

* Fix: Removed tag stripping from `ToSpeech()` method of the `TextToSpeech` service.
* New: The `Conversation` service now accepts full conversation payload in overloaded `Message()` method.
* Fix: Removed `SetLastWriteTime()` for Android platform  in the data cache because of a known android issue.
```https://code.google.com/p/android/issues/detail?id=15480```


## Version 0.7.0
_2016-07-29_

* New: Visual Recognition: Added retraining functionality.
* New: Visual Recognition: Use byteArray data to classify, detect faces and recognize text.
* Fix: Updated integration testing.


## Version 0.6.1
_2016-07-17_

* Fix: Updated documentation

## Version 0.6.0

_2016-07-15_

* New: Added `Document Conversion` abstraction
* New: Added `AlchemyData News` abstraction
* New: Added `Retrieve and Rank` abstraction
* New: Added `Conversation` abstraction
* Fix: Added `LanguageTranslation` and `LanguageTranslator`

## Version 0.5.0

_2016-06-24_

 * New: Added `Alchemy Language` abstraction
 * New: Added `Personality Insights` abstraction
 * Fix: Added `Tone Analyzer` to the Configuration Editor
 * Fix: Added `Tradeoff Analytics` to the Configuration Editor
 * Fix: Added `Conversation` to the Configuration Editor
 * Fix: Added `Personality Insights` to the Configuration Editor
 * Fix: Added `Alchemy Language` to the Configuration Editor
 * Fix: Added `Visual Recognition` to the Configuration Editor

## Version 0.4.0

_2016-06-09_

 * New: Added `Tone Analyzer v3` abstraction
 * New: Added `Tradeoff Analytics` abstraction
 * New: Added `Conversation` abstraction
 * New: Added `Visual Recognition v3` abstraction
 * Fix: Creating test project dynamically for Travis CL integration
 * Fix: Refactored Language Translation to Language Translator
 * Fix: Widget examples sprite references were disconnected

## Version 0.3.0

_2016-04-29_

 * Fix: Make SDK application agnostic
 * Fix: Rewrite README
 * New: Added example code snippets showing how to access low level services
 * Fix: Restructured SDK to put non-core components in Examples
 * Fix: Fixed several usability issues
 * Fix: Revised several aspects of the SDK to match the formats of other WDC SDKs