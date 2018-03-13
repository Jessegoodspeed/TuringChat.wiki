
[JSON web token(JWT) based authentication in Django](https://medium.com/python-pandemonium/json-web-token-based-authentication-in-django-b6dcfa42a332) <-- contains a helpful chart to understand the flow of authentication

[How to implement Token Authentication in Django](https://chrisbartos.com/articles/how-to-implement-token-authentication-with-django-rest-framework/)

When the user is logged in, the front end requests to the backend should include the token in their HTTP headers:
```
Authorization: Token YWxhZGRpbjpvcGVuc2VzYW1l
```
[More about Authorization in HTTP headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization)
