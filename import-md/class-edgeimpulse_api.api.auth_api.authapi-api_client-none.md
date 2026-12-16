---
coverY: 0
---

# class edgeimpulse\_api.api.auth\_api.AuthApi(api\_client=None)

Bases: `object`

## discourse(sso: StrictStr\[StrictStr], sig: StrictStr\[StrictStr], \*\*kwargs)

Discourse

Log in a user to the forum. This function is only available through a JWT token.

* **Parameters**
  * **sso** (_str_) – Single sign-on token (required)
  * **sig** (_str_) – Verification signature (required)
  * **async\_req** (_bool_\*, \*_optional_) – Whether to execute the request asynchronously.
  * **\_preload\_content** (_bool_\*, \*_optional_) – if False, the urllib3.HTTPResponse object will be returned without reading/decoding response data. Default is True.
  * **\_request\_timeout** – timeout setting for this request. If one number provided, it will be total request timeout. It can also be a pair (tuple) of (connection, read) timeouts.
*   **Returns**

    Returns the result object. If the method is called asynchronously, returns the request thread.
*   **Return type**

    None

## readme(\*\*kwargs)

Readme.io

Log in a user to the docs. This function is only available through a JWT token.

* **Parameters**
  * **async\_req** (_bool_\*, \*_optional_) – Whether to execute the request asynchronously.
  * **\_preload\_content** (_bool_\*, \*_optional_) – if False, the urllib3.HTTPResponse object will be returned without reading/decoding response data. Default is True.
  * **\_request\_timeout** – timeout setting for this request. If one number provided, it will be total request timeout. It can also be a pair (tuple) of (connection, read) timeouts.
*   **Returns**

    Returns the result object. If the method is called asynchronously, returns the request thread.
*   **Return type**

    None
