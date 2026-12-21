# agenticos-client-id

A public client ID metadata document for one self-hosted AgenticOS install.
It lets that install sign in to MCP servers that identify clients by a
metadata address instead of open registration.

The file holds no secret: an app name and the one address the sign-in may
return to, which is reachable only on a private network.
