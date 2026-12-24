# Firebase Analytics WebView Bridge — GTM Tag Template

[日本語版はこちら](README.ja.md)

A Google Tag Manager (GTM) custom tag template for sending events and user properties from a web page in an in-app WebView to the app's Firebase Analytics SDK.

## Overview

When a web page is loaded inside a mobile app's WebView, the standard gtag.js or GA4 tag cannot send event data to the app's Firebase Analytics SDK (the GA4 app stream).
Tags created from this template call the following native interfaces implemented in the app, so that events are recorded in the app stream:

- **Android**: `AnalyticsWebInterface.logEvent` / `AnalyticsWebInterface.setUserProperty`
- **iOS**: `webkit.messageHandlers.firebase.postMessage`

The tag detects at runtime whether the Android or the iOS interface is available.
To use this template, the native interface must already be implemented in the app.

**Firebase official documentation**: [Use Analytics in a WebView](https://firebase.google.com/docs/analytics/webview)

## Requirements

- Google Tag Manager Web container
- An app that hosts the WebView, with the Firebase Analytics SDK installed and the native interface for WebViews implemented ([setup instructions](https://firebase.google.com/docs/analytics/webview#implement-native-interface))

The official documentation also has you implement a "JavaScript handler" on the web page. This template does that job, so you do not need to implement one.

## Installation

The template is available from the Community Template Gallery.

1. In your GTM Web container, open **Templates**
2. In the Tag Templates section, click **Search Gallery**
3. Search for "Firebase Analytics WebView Bridge by Ayudante" and select it
4. Click **Add to workspace**

## Configuration

### Google Tag: Settings Variable *(optional)*

Enable this to load shared event parameters and user properties from a Google Tag Settings variable.

- If the same parameter or user property name is set both in the settings variable and in this tag, this tag's value takes precedence
- However, if the value set in this tag resolves to `undefined`, the settings variable value is used (the same behavior as the standard GA4 event tag)
- If the selected variable does not return an object, it is ignored
- `user_properties` in the variable is not sent as an event parameter. Each entry in it is set as a user property (see [User Properties](#user-properties))
- Web-only `gtag.js` config parameters in the variable are not sent to Firebase. They control measurement in the browser, such as cookies and destinations, and are not needed for app measurement. The following parameters are removed: `allow_ad_personalization_signals`, `allow_google_signals`, `client_id`, `cookie_domain`, `cookie_expires`, `cookie_flags`, `cookie_path`, `cookie_prefix`, `cookie_update`, `first_party_collection`, `ignore_referrer`, `send_page_view`, `server_container_url`, `transport_url`, `update` (see also the [GA4 config reference](https://developers.google.com/analytics/devguides/collection/ga4/reference/config))

### Event Name

The Firebase Analytics event name (e.g. `screen_view`, `purchase`).

- Must start with a letter
- Can contain only letters, numbers, and underscores
- Can be up to 40 characters long
- Leave blank to send user properties only, without logging an event

**Restricted prefixes**: Must not start with `_`, `firebase_`, `ga_`, `google_`, or `gtag.`

See also: [Firebase event names reference](https://firebase.google.com/docs/reference/cpp/group/event-names)

### Event Parameters

Key-value pairs sent as event parameters. Parameter names follow the same rules as the event name (max 40 characters). Parameter values longer than 100 characters are truncated.

The following key names are handled differently:

- `items`: cannot be used. Use the dedicated **Items (Array Variable)** field instead (entering it in the GTM UI causes an error)
- The web-only `gtag.js` config parameters listed in the [settings variable section](#google-tag-settings-variable-optional): cannot be used. Entering one in the GTM UI causes an error, and any included in the settings variable are removed at runtime
- `user_properties`: not sent as an event parameter. If you set its value to a variable that returns an object, each entry is set as a user property, in the same way as `user_properties` in the settings variable. If the **User Properties** table has a property with the same name, the value in the table takes precedence. Non-object values are ignored

#### Page Parameters (Automatic) *(optional)*

The radio buttons at the top of the **Event Parameters** section control whether page information is added automatically as event parameters:

- `page_location`: the page URL (without the `#` and anything after it)
- `page_title`: the page title
- `page_referrer`: the URL of the previous page (equivalent to `document.referrer`)

The default is **Do not add automatically**.

When set to **Add automatically**:

- If the same parameter name is set in the settings variable or in the event parameters table, that value takes precedence
- Parameters whose value is empty (e.g. `page_referrer` on a page with no referrer) are not sent
- As with other parameters, values longer than 100 characters are truncated. Note that `page_location` can easily exceed this limit

#### Campaign Parameters from UTM (Automatic) *(optional)*

The second set of radio buttons in the **Event Parameters** section controls whether `utm_*` query parameters in the current page URL are added automatically as event parameters. The parameter names are the same as those recorded by the GA4 web tag.

| URL query parameter | Event parameter |
|---|---|
| `utm_source` | `source` |
| `utm_medium` | `medium` |
| `utm_campaign` | `campaign` |
| `utm_id` | `campaign_id` |
| `utm_term` | `term` |
| `utm_content` | `content` |

The default is **Do not add automatically**.

When set to **Add automatically**:

- If the same parameter name is set in the settings variable or in the event parameters table, that value takes precedence
- `utm_*` parameters that are missing from the URL or have an empty value are not sent
- Values longer than 100 characters are truncated

**Note**: on app data streams, these are recorded as regular event parameters. They are not reflected in GA4 traffic acquisition dimensions such as "Session source / medium".

#### Items (Array Variable) *(optional)*

Enable **Send items parameter** to send an `items` array to Firebase (required for e-commerce events such as `purchase`). Select a GTM variable that returns an array of item objects. Arrays cannot be sent from the event parameters table, so `items` has its own field.

If `quantity` or `index` in an item is a number, any decimal part is dropped so that it is passed to the native interface as an integer. The Firebase Analytics SDK requires integers for these fields (`Long` on Android, `Int` on iOS).

If the selected variable returns an empty array or a non-array value, the `items` parameter is not sent.

#### Native Interface Customization for items

The native interface sample implementations shown in the [official documentation](https://firebase.google.com/docs/analytics/webview#implement-native-interface) are not designed for sending the `items` array. If you use `items`, make the following customizations.

##### Android

The [`bundleFromJson` method in the official sample](https://github.com/FirebaseExtended/analytics-webview/blob/79ca8cb28df94241ca64dc3324b5fec82e78e6c1/android/app/src/main/java/com/google/firebase/quickstart/analytics/webview/AnalyticsWebInterface.java#L61-L93) handles only String, Integer, and Double values, so arrays are not sent. Add `JSONArray` handling so that `items` is converted to an array of `Bundle` objects.

```java
private Bundle bundleFromJson(String json) {
    Bundle bundle = new Bundle();
    try {
        JSONObject jsonObject = new JSONObject(json);
        Iterator<String> keys = jsonObject.keys();
        while (keys.hasNext()) {
            String key = keys.next();
            Object value = jsonObject.get(key);
            if (value instanceof String) {
                bundle.putString(key, (String) value);
            } else if (value instanceof Integer) {
                bundle.putInt(key, (Integer) value);
            } else if (value instanceof Long) {
                bundle.putLong(key, (Long) value);
            } else if (value instanceof Double) {
                bundle.putDouble(key, (Double) value);
            } else if (value instanceof Boolean) {
                bundle.putBoolean(key, (Boolean) value);
            } else if (value instanceof JSONArray) {
                // Handle the items array
                JSONArray array = (JSONArray) value;
                Bundle[] bundles = new Bundle[array.length()];
                for (int i = 0; i < array.length(); i++) {
                    bundles[i] = bundleFromJson(array.getJSONObject(i).toString());
                }
                bundle.putParcelableArray(key, bundles);
            }
        }
    } catch (JSONException e) {
        Log.e(TAG, "bundleFromJson failed", e);
    }
    return bundle;
}
```

##### iOS

A JavaScript number sent via `postMessage` arrives in Swift as an `NSNumber`. `quantity` and `index` must be passed to the SDK as `Int`; if an `NSNumber` backed by a `Double` is passed as is, the value may be recorded as `0`. Convert these two fields to `Int` after receiving the message.

```swift
func userContentController(_ userContentController: WKUserContentController,
                           didReceive message: WKScriptMessage) {
    guard let body = message.body as? [String: Any] else { return }
    guard let command = body["command"] as? String else { return }
    guard let name = body["name"] as? String else { return }

    if command == "setUserProperty" {
        guard let value = body["value"] as? String else { return }
        Analytics.setUserProperty(value, forName: name)
    } else if command == "logEvent" {
        guard var params = body["parameters"] as? [String: NSObject] else { return }
        // Convert integer fields (quantity, index) to Int to avoid them being
        // passed as Double and recorded as 0
        if let items = params["items"] as? [[String: Any]] {
            let normalizedItems: [[String: Any]] = items.map { item in
                var normalized = item
                for field in ["quantity", "index"] {
                    if let value = item[field] as? NSNumber {
                        normalized[field] = value.intValue
                    }
                }
                return normalized
            }
            params["items"] = normalizedItems as NSObject
        }
        Analytics.logEvent(name, parameters: params)
    }
}
```

### User Properties

Key-value pairs set as Firebase Analytics user properties. Property names must start with a letter, use only letters, numbers, and underscores, and be no longer than 24 characters. Values longer than 36 characters are truncated.

If a user property with the same name is set in more than one place, the order of precedence is as follows:

1. The value in this table
2. `user_properties` in the event parameters table
3. `user_properties` in the settings variable

**Restricted prefixes**: Must not start with `_`, `firebase_`, `ga_`, or `google_`

### Value Type Handling

Event parameter and user property values are handled according to their type, as follows.

| Value type | Behavior |
|---|---|
| string / number | Sent as-is. Numbers set as user property values are converted to strings (the native interfaces only accept string values) |
| boolean | Converted to the string `'true'` / `'false'` |
| object / array / function | Not sent (use the dedicated Items field for `items`; for `user_properties`, see [Event Parameters](#event-parameters)) |
| `undefined` | Treated as not set. If the settings variable has a value with the same name, that value is used |
| `null` | Sent as-is. Overrides any value with the same name in the settings variable |

## Runtime Behavior

- The Android interface is checked first; if found, it is used
- If the Android interface is not found, the iOS interface is used
- If neither interface is found, the tag finishes without sending anything (its status is reported as successful)
- When a value is truncated or left out, a message is logged to the browser console (in preview mode only)
- If the event name is blank and there are no user properties to send, the tag treats this as a misconfiguration and fails (visible in preview mode)

## Recommended Setup 1: Preventing Data from Being Sent to Unintended GA4 Properties

Web pages with this tag may also be opened in the WebView of a third-party app, such as a social media app. If that app implements Firebase Analytics and a native interface with the same name, your event data could be sent to the third party's GA4 property.
To prevent this, we recommend using the User-Agent or similar information to identify your own app, and configuring the tag so that it does not fire in third-party apps. Because of GTM sandbox restrictions, the template itself cannot restrict its behavior by User-Agent.

The following is an example setup.

### Create a Variable: "cjs - Official App Verification"

This variable returns `true` when both of the following conditions are met, and `false` otherwise.

- The User-Agent contains a string that identifies your app
- The native interface is available (GTM can send events to Firebase)

#### Variable type

Custom JavaScript variable

#### Custom JavaScript

Replace `'INSERT HERE YOUR APP USER AGENT KEY'` with a string that appears only in the User-Agent of the app you want to measure.

```js
function(){
  var USER_AGENT_KEY = 'INSERT HERE YOUR APP USER AGENT KEY';

  var isAccessFromOfficialApp = navigator.userAgent.indexOf(USER_AGENT_KEY) > -1;
  var isNativeInterfaceAvailable = !!(window.AnalyticsWebInterface || window.webkit && window.webkit.messageHandlers && window.webkit.messageHandlers.firebase);
  return isNativeInterfaceAvailable && isAccessFromOfficialApp;
}
```

### Create a Trigger: "event - .* - excl. Official App WebView"

This trigger fires when the variable above is `false`, that is, when the page is opened outside the target app's WebView or the native interface is not available.
Add it as an [exception trigger](https://support.google.com/tagmanager/answer/7679318) (also called a blocking trigger) to the tags created from this template, so that they do not fire in the WebViews of third-party apps.

#### Trigger type

Custom Event trigger

#### Event name

```
.*
```

Select the **Use regex matching** checkbox.

#### This trigger fires on

Some Custom Events

Fire this trigger when an Event occurs and all of these conditions are true:

`{{cjs - Official App Verification}}` equals `false`

## Recommended Setup 2: Preventing Duplicate Data in GA4

If a standard GA4 tag and a tag created from this template both fire in a WebView and send data to the same GA4 property, a single user action is counted twice, once in the web stream and once in the app stream. To prevent this, add the following exception trigger to your standard GA4 tags so that they do not fire in the target app's WebView.

### Create a Variable: "cjs - Official App Verification"

Use the variable created in Recommended Setup 1.

### Create a Trigger: "event - .* - Official App WebView"

This trigger fires when the variable above is `true`, that is, when the page is opened in the target app's WebView and the native interface is available.
Add it as an exception trigger to your standard GA4 tags, so that no data is sent to the GA4 web stream from the target app's WebView.

#### Trigger type

Custom Event trigger

#### Event name

```
.*
```

Select the **Use regex matching** checkbox.

#### This trigger fires on

Some Custom Events

Fire this trigger when an Event occurs and all of these conditions are true:

`{{cjs - Official App Verification}}` equals `true`

## Notes

- This template is for GTM Web containers only
- For the tags to work, the GTM Web container must be loaded on the page shown in the WebView. Some apps and sites are set up not to load GTM in WebViews, so check this beforehand
- Event names, parameter names, and user property names are checked against the naming rules only when typed directly into the GTM UI. Names supplied through variables are not checked, so make sure that they follow the Firebase naming rules

## License

Licensed under the [Apache License, Version 2.0](LICENSE).

## Author

[Ayudante, inc.](https://ayudante.jp)
