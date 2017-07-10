# Ribose API Guide

This guide reflects our current web API at [ribose.com](https://www.ribose.com).

## Notes

* Most of the endpoints are RESTful.
* As of now, endpoints are not versioned.  This may change in the future.

## Sample end-points

### Authentication

#### Logging in

*Request*
```
POST /login
```
* `utf8`	UTF-8 String e.g. `"✓"`
* `authenticity_token`	String, for CSRF prevention
* `invitation_code`	String
* `return_to`	String, the URL redirection parameter
* `user[username]`	String, could be a username or an email
* `user[password]`	String
* `user[remember_me]`	`"1"` for `true` or `"0"` for `false`

*Response*

Redirects to `/`.

#### Logging out

*Request*
```
DELETE /logout
```
* No params needed

*Response*

204 No Content

## Footnote

This guide is maintained by Ribose Inc.
