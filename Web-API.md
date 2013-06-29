This page specifies the REST interface which is used to make AJAX calls during normal operation of the website. All communications are, or currently being migrated to valid JSON.

## User Accounts
### Registration
POST /register

#### Request
The implementation of verifying that two password entries match is performed on the client side (javascript).
__Sample__
```javascript
{
  'username': 'user1',
  'password': 'mypassword',
  'email': 'user@example.com'
}
```

#### Response
Empty array denotes success.
__Sample__
```javascript
{
  'errors': ['Error1', 'Error2']
}
```