This page specifies the interface which is used to make AJAX calls during normal operation of the website. All communications are, or currently being migrated to valid JSON.

The current implementation is REST-compliant, but also supports sessions.

Public/Private denotes whether the client has to be logged in (authorized) to make use of API.

## User Accounts

### POST /api/user/login (Public)
Logs in user (by setting session data).
#### Request
##### Sample
```javascript
{
  'username': 'user1',
  'password': 'mypassword'
}
```

#### Response
Empty array denotes success. Upon success, server sets session data (which depends on the client-side cookie).
##### Sample
```javascript
{
  'errors': ['Error1', 'Error2']
}
```

### POST /api/user/register (Public)
Registers user, inserting details into database.
#### Request
The implementation of verifying that two password entries match is performed on the client side (javascript).
##### Sample
```javascript
{
  'username': 'user1',
  'password': 'mypassword',
  'email': 'user@example.com'
}
```

#### Response
Empty array denotes success.
##### Sample
```javascript
{
  'errors': ['Error1', 'Error2']
}
```