## Background
The system was designed to use a custom web-based user interface, but a REST API has also been implemented to provide separation of concerns and the potential for other forms of interaction (such as apps) in the future.

This page specifies the interface which is used to make AJAX calls during normal operation of the website. All communications are, or currently being migrated to valid JSON.

The current implementation is REST-compliant, but also supports sessions.

__Public__ denotes that the client does not have to be logged in or authorized to make use of API call.

## Authorization