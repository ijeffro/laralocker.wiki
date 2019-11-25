Get all the Learning Locker® roles.
```php 
LearningLocker::roles()->get();
```
&nbsp;&nbsp;

Get a single Learning Locker® role by a role's `$id`.
```php 
LearningLocker::role($id)->get();
```
&nbsp;&nbsp;

Delete a single Learning Locker® role by a role's `$id`.
```php 
LearningLocker::role($id)->delete();
```
&nbsp;&nbsp;

Create a single Learning Locker® role by a role's `$id`.
```php 
LearningLocker::role()->create($data);
```
&nbsp;&nbsp;

Update a single Learning Locker® role by a role's `$id`.
```php 
LearningLocker::role($id)->update($data);
```
&nbsp;&nbsp;

<h2>Data Structure</h2>
<p>You can use either an object or an array when creating or updating a Learning Locker® role.</p>
&nbsp;&nbsp;

<h3>Example Object</h3> &nbsp;

```json
{
  "_id" : "59c2371c16bc715f83c34501",
  "createdAt" : "2017-09-19T12:58:58.884Z",
  "updatedAt" : "2017-09-19T12:58:58.884Z",
  "title" : "Example Role",
  "owner_id" : "59c2371c16bc715f83c34502",
  "organisation" : "59c2371c16bc715f83c34503",
  "scopes" : [
    "all"
  ]
}
```

&nbsp;&nbsp;

<h3>Example Array</h3> &nbsp;

```php
[
  "_id" => "59c2371c16bc715f83c34501",
  "createdAt" => "2017-09-19T12:58:58.884Z",
  "updatedAt" => "2017-09-19T12:58:58.884Z",
  "title" => "Example Role",
  "owner_id" => "59c2371c16bc715f83c34502",
  "organisation" => "59c2371c16bc715f83c34503",
  "scopes" => [
    "all"
  ]
]
```

<h2>Organisation Scopes</h2>
<p>An organisation scope is a scope that is applied to a user per organisation. Available scopes:</p>
&nbsp;&nbsp;

```php
all
org/public/dashboard/view
org/public/dashboard/edit
org/all/dashboard/view
org/all/dashboard/edit
org/public/visualisation/view
org/public/visualisation/edit
org/all/visualisation/view
org/all/visualisation/edit
org/public/journey/view
org/public/journey/edit
org/all/journey/view
org/all/journey/edit
org/public/statementForwarding/view
org/public/statementForwarding/edit
org/all/statementForwarding/view
org/all/statementForwarding/edit
org/all/query/view
org/all/query/edit
org/all/export/view
org/all/export/edit
org/all/download/view
org/all/download/edit
org/all/persona/manage
org/all/store/manage
org/all/user/manage
org/all/client/manage
org/all/role/manage
org/all/organisation/manage
```