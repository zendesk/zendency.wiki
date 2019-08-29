##### Run Project
Port can be defined in the `package.json` but defaults to `4567` which is used by Zendesk App Framwork in development and can be trigger by running Support with `?zat=true` as well as disabling cross domain security since apps are run in an iframe from localhost

```Shell
zendency development
```

---

You'll need to add the `ZAF_SDK` to your `index.html`
```html
<script type="text/javascript" src="https://static.zdassets.com/zendesk_app_framework_sdk/2.0/zaf_sdk.min.js"></script>
```

After that you can access it by importing the client as such:
```javascript
import zafClient from 'zafClient'
```

---

##### Bundle project for Zendesk Marketplace
Bundles your project for being uploaded to Zendesk Marketplace or as private app

```Shell
zendency bundle {optional filename}
```

---

##### Example package.json file for Zendesk App

```javascript
{

"devDependencies": {
  "zendency": "zendesk/zendency#v3.2.2"
},

"scripts": {
  "start": "zendency development",
  "bundle": "zendency bundle $1",
},

// Entry point for app
"main": "./src/",

// Javascript files to compile (can be ignored but needs to return an empty array)
"compiler": [
  {
    "from": "./src/javascript/main.js", // Path from root
    "to": "./javascript/main.js" // Relative path from index.html
  }
],

// Files to copy over to your bundle
"files": [
  "./src/images/logo.png",
  "./src/images/logo-small.png",
  "./src/images/icon_ticket_editor.svg",
  "./src/index.html",
  "./src/stylesheet/"
],

// Default parameter values to be used in manifest.json
// Environment variables can be used by writing them as such $TOKEN
"parameters": {
  "token": "$TOKEN",
  "hasFeature": true
}

// Path to translation file needed for Zendesk App
"directories": {
  "translations": "./src/translations"
}
```
