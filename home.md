<a id="top"></a>

# **Google Sign-In**

Google Sign-In manages the OAuth 2.0 flow and token lifecycle, simplifying your integration with Google APIs.

* Show sign-in account selector
* Sign out of your account

> [!NOTE]
>
>  The Sign In functionality is available on Android, iOS/tvOS and HTML5 using the SDK as well as on all other platforms using OAuth.

## Guides

This section contains guides to get started with the Google Sign-In extension.

* [Setup](setup)

## Functions

This is the list of available functions for the Google Sign-In extension.

* [GoogleSignIn_Show](home#googlesignin_show)
* [GoogleSignIn_SignOut](home#googlesignin_signout)
* [GoogleSignIn_LoginOAuth](home#googlesignin_loginoauth)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GoogleSignIn_Show

This function shows the Google overlay popup to select a Google account to sign up with.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GoogleSignIn_Show()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"GoogleSignIn_Show"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the requested task was successful|
|idToken|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An ID token (authentication token) that you can send to your server.|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GoogleSignIn_SignOut

This function signs out the currently signed in user, if any.

> [!WARNING]
>
>  This function is not compatible with HTML5 and will result in a no-op call.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GoogleSignIn_SignOut()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"GoogleSignIn_SignOut"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the requested task was successful|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GoogleSignIn_LoginOAuth

This function starts the OAuth process for logging in with a Google account.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GoogleSignIn_LoginOAuth(state, scopes=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|state|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A unique state string used for security and validation during the OAuth process.|
|scopes|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The scopes that will be requested when performing the OAuth authorization. Defaults to `"openid email profile"`.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"GoogleSignIn_LoginOAuth"`|
|redirect_uri|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The redirect URL as set in the Extension Options|
|client_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Client ID as set in the Extension Options|
|state|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The state value passed in the original function call|

<br>

**Example:**

```gml
GoogleSignIn_LoginOAuth(state);
```
The above code starts the OAuth login process for logging in with a Google account. Since the optional `scopes` parameter isn't provided, the default scopes are requested.
The function call will bring up a browser window in which the user can grant your game access to the requested scopes on the user's behalf.

The function finally triggers a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm):
```gml
/// Async - Social Event
if (async_load[? "type"] == "google_signin_login_oauth") {
    // At this point the OAuth happened within the server
    // we need to query the token from the server now.
    alarm[0] = game_get_speed(gamespeed_fps);
}
```

If the user confirms, an authorisation code is sent to the URL that you've set under **OAuth Redirect URL** in the [Extension Options](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Extensions.htm#extension_options).
The Redirect URL is a URL on your own server to which the authorisation code is sent. Your server code needs to handle receiving the code and then send a POST request to the following endpoint to exchange the code for the access token: `https://oauth2.googleapis.com/token`. See the demo project for more information on what to include in the request to this endpoint.

If all went well, at one point your server will have received the access token. It is then up to your game to periodically (e.g., using an [Alarm Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm)) send a POST request to the same server (to the search URL) to check if it has the token. The code to do this might look as follows:

```gml
/// Alarm 0 Event
var _headers = ds_map_create();
ds_map_add(_headers, "Content-Type", "application/json");

var _body = json_stringify({ state: state });

search_request = http_request(search_url, "POST", _headers, _body);
ds_map_destroy(_headers);
```

The HTTP request will either return a valid token or no token (e.g., when the server hasn't received the token yet) in the [Http Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/HTTP.htm).
If no valid token was received, a new HTTP request can be made after a certain amount of time (e.g., after 1 second).
To limit the number of HTTP requests sent to your server this can be limited to a maximum number of tries.

<br>

<br>