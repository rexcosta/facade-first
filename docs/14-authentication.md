# 14. Authentication and sessions

The HTTP client does the authentication of requests. This document does not tell how the HTTP client does this (token storage, token refresh, and HTTP 401 responses). No other layer uses tokens.

- When the app builds the backend, it supplies the HTTP client through the configuration. The backend gives the HTTP client to the network layer. Thus, all facades and modules use the same session.
- The facade does not call the HTTP client. Only network data sources call it.
- If the token refresh is not satisfactory, the HTTP client gives an error. The network layer maps it to its "no permission" error. Then the repositories give the public "session expired" error.
