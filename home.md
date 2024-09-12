<a id="top"></a>

# **Google Sign-In**

Google Sign-In manages the OAuth 2.0 flow and token lifecycle, simplifying your integration with Google APIs.

* Show sign-in account selector
* Sign out of your account

## Guides

This section contains guides to get started with the Google Sign-In extension.

* [Setup](setup)

## Functions

This is the list of available functions for the Google Sign-In extension.

* [GoogleSignIn_Show](home#googlesignin_show)
* [GoogleSignIn_SignOut](home#googlesignin_signout)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GoogleSignIn_Show

Shows the google overlay popup to select a google account to sign up with.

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

Signs out the current signed-in user if any.

> [!WARNING]
>
>  This function is not compatible with HTML5 and will result in a no-op call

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