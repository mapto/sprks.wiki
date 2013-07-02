## Background
The system was designed to use a custom web-based user interface (using sessions), but a REST API has also been implemented to provide separation of concerns and the potential for other forms of interaction (such as single page applications and mobile apps).

This page specifies the interface which is used to make AJAX calls during normal operation of the website. All communications are in JSON.

__Public__ denotes that the client does not have to be logged in or authorized to make use of API call.

## Authorization
When a request is made (regardless of whether it's part of the REST API), a unified authorization method is used to check whether the client is authorized to make such requests. This methods first checks the HTTP authorization header, and if that fails, looks up session data. Thus the same controllers can be used to handle both standard REST calls and AJAX requests from the web interface.

### HTTP Authorization

### Session