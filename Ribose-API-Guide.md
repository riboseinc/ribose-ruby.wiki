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

### Informational

#### Miscellany

*Request*

```
GET /app_data
```
* No params needed

*Response*

This returns several things:
* `self_profile` :Hash - user ID, name, login name, activity profile (for the activity gauge, we can use 'last30days' divided by 100 for how full the bar should be)
* `status_message` :NullOr[String] - can sometimes be seen in the mockups underneath the names of users
* `number_of_connections` :Number - how many people you're connected with
* `notification` :Hash - the last received notification item ID, and the last read notification item ID

#### Settings

*Request*
```
GET /settings
```
* No params needed

*Response*

This returns an Array of Hashes:
* One such hash represents the User's settings within Ribose.  Its `'type'` would be `'Setting::Personal'`
  * If timezone is set, it would be found here, as `'time_zone'`.
    * Also, `time_format` :String
      * options: `%w(%I:%M%p %H:%M)`
    * and `date_format`:String
      * options: `%w(%d/%m/%Y %m/%d/%Y %d.%m.%Y %m.%d.%Y %Y-%m-%d)`
* All other hashes would be Space settings, with type `'Settings::UserSpace'` (relevant to being a Space member) or `'Settings::Space'` (relevant to being a Space Admin, i.e. Space settings applied to all Space members)

#### Settings

*Request*
```
GET /spaces
```
* No params needed

*Response*

This returns an Array of Hashes, each Hash representing a Space of which the user is a member of, containing the following attributes:
* `id`:Number - the Space ID
* `name`:String - of the Space
* `joined_at`:DateTimeString - of when the User joined the Space
* `created_at`:DateTimeString - of when the Space was created
* `owned_roles`:Array - of Hashes, each representing a Space role related to the Space
* `access`:String
  * `options`: `%w(open closed private custom)`
* `active`:Boolean - whether the Space is "active" or not
* `admin`:Boolean - whether the User is an admin of the Space
* `owner`:Boolean - whether the User is the owner of the Space (one Space has one owner)
* `role_name`:String
  * `options`: `Administrator | Member | Read only`
* `description`:String - of the Space
* `members_count`:Number
* `visibility`:String
  * `options`: `%w(visible visible_name invisible)`
    * `visible` means all Ribose members could see both the name and the description of the Space
    * `visible_name` (could be obsolete soon, status still uncertain) is the same as visible except for the description
    * `invisible` means only the Space members could see the Space name and description

#### Space members

*Request*

```
GET /spaces/:id/members
```
* `id` UUID of the Space

*Response*

objects:Array of Hashes, each representing a Space member of the Space, containing:
* User ID
* `connected`:Boolean
* `mutual_spaces`:Array - of Space IDs that are mutual between the Use and the Space member
* `owner`:Boolean
* `admin`:Boolean
* `role_name_in_space`:String (same selection as `role_name` above)
* `indices`:Hash - to be elaborated below
* `total`:Number - the total number of items in the collection, and not just those returned. On our Rails server, we implemented some kind of pagination so that the default number of objects returned is limited to 10, 25 or 50 (or some other numbers). `indices` is a Map from the order within the result set -> the actual object ID.


#### User connections

*Request*

```
GET /connections
```

* No params needed

*Response*

* RESTfulness status: assume unRESTful.
  * We're in the process of reworking certain routes and this is one area of impact. It'll be RESTful but for now, assume that it isn't, so POST/PUT/DELETE may not work.

* Array of Hashes, each representing a connected user, containing:
  * user ID
  * user login
  * `jid`:String - the Jabber / XMPP ID of the User, used for Chat
  * mutual space IDs
  * name
  * status message

## Footnote

This guide is maintained by Ribose Inc.
