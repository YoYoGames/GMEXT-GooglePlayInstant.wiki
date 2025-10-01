<a id="top"></a>

# **Google Play Instant**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [googleplayinstant_is_instant_app](home#googleplayinstant_is_instant_app)
* [googleplayinstant_set_instant_app_cookie](home#googleplayinstant_set_instant_app_cookie)
* [googleplayinstant_get_instant_app_cookie_max_size](home#googleplayinstant_get_instant_app_cookie_max_size)
* [googleplayinstant_get_instant_app_cookie](home#googleplayinstant_get_instant_app_cookie)
* [googleplayinstant_get_instant_app_data](home#googleplayinstant_get_instant_app_data)
* [googleplayinstant_read_instant_app_data](home#googleplayinstant_read_instant_app_data)
* [googleplayinstant_show_install_prompt](home#googleplayinstant_show_install_prompt)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# googleplayinstant_is_instant_app

Checks if application loaded as instant experience.

<br>

**Syntax:**

> ```gml
> googleplayinstant_is_instant_app()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# googleplayinstant_set_instant_app_cookie

Save byte array in cookies to be able get access to this data in installable application.

<br>

**Syntax:**

> ```gml
> googleplayinstant_set_instant_app_cookie()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# googleplayinstant_get_instant_app_cookie_max_size

Gets the maximum size in bytes of the cookie data an instant app can store on the device.

<br>

**Syntax:**

> ```gml
> googleplayinstant_get_instant_app_cookie_max_size()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# googleplayinstant_get_instant_app_cookie

Load byte array from cookies that were saved in instant application.

<br>

**Syntax:**

> ```gml
> googleplayinstant_get_instant_app_cookie()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# googleplayinstant_get_instant_app_data

Fetches data from the current instant app. This function needs to be called prior to [googleplayinstant_read_instant_app_data](home#googleplayinstant_read_instant_app_data).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> googleplayinstant_get_instant_app_data()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"googleplayinstant_get_instant_app_data"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If the operation of successful or not.|
|exception|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# googleplayinstant_read_instant_app_data

This function will read app data into a buffer. You need to call [googleplayinstant_get_instant_app_data](home#googleplayinstant_get_instant_app_data) and wait for its async event to trigger before calling this function.
The return value is the amount of bytes read from the app data (-1 will represent the end of the stream and 0 will represent an error while reading).

> [!WARNING]
>
>  The function will not resize the input buffer when reading from the file stream. You will need to make sure the length argument is valid in regards to the offset and the buffer size.

<br>

**Syntax:**

> ```gml
> googleplayinstant_read_instant_app_data(offset, length, buffer_address)
> ```

|Argument|Type|Description|
|----|----|----|
|offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset to be used when writting to the buffer|
|length|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes to read from the cached app data|
|buffer_address|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The return of [buffer_get_address](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_get_address.htm) for a Id.Buffer|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# googleplayinstant_show_install_prompt

Shows a dialog that allows the user to install the current instant app.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> googleplayinstant_show_install_prompt()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"googleplayinstant_show_install_prompt"`|

<br>

<br>