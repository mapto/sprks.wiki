## Background
The project was originally designed to use its custom web-based interface for users to interact with the system. However, the focal point of the project was the backend of the system, and in order to potentially allow other interfaces to this backend, it was decided that the communications between the server and client be standardized.

This page specifies the interface which is used to make AJAX calls during normal operation of the website. All communications are, or currently being migrated to valid JSON.

The current implementation is REST-compliant, but also supports sessions.

__Public__ denotes that the client does not have to be logged in or authorized to make use of API call.

## Authorization