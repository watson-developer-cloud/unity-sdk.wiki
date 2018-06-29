For Asset Store releases, pull the latest release into the `asset-store-release` branch.

- [ ] Remove the Travis directory
- [ ] Remove `.editorconfig`, `.travis.yml` and `Doxyfile`
- [ ] Remove integration tests `Scripts/UnitTests`
- [ ] Remove Sandcastle generator files `Scripts/Editor/Help`
- [ ] Remove `Docs` directory
- [ ] Generate html documentation by running `SupportingFiles/convert-markdown-documentation.ps1`
- [ ] Resolve all warnings
- [ ] Revise Watson Services section of README.html
    - [ ] Add `<br />` before each `*` to break up services
    - [ ] Remove `/` before each url in the services
    - [ ] Append `/index.html` to each url in the services
- [ ] Remove `SupportingFiles` directory after documentation is complete
- [ ] In `Constants.cs` set the following
    ```
    public const string TRACKING_QUERY_PARAM = "target=/developer/watson&cm_mmc=Display_UnitySDK-_-Developer_Innovation-_-WW_WW-_-unity_sdk_watson_dw";;
    ```
- [ ] In `README.html` revise the signup link
    ```
    <li>An IBM Cloud account. If you don't have one, <a href="http://console.bluemix.net/registration?target=/developer/watson&cm_mmc=Display_UnitySDK-_-Developer_Innovation-_-WW_WW-_-unity_sdk_watson_dw">sign up</a>.</li>
    ```