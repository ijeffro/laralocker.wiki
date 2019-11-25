<p>Roles contain a set of permissions, of which then users can be assigned.</p>

It is accessible through the following HTTP interfaces:
* <a href="https://docs.learninglocker.net/http-rest/">REST HTTP Interface</a> via `http://www.example.org/api/v2/role`.
<br>

Get all the Learning Locker® roles.
```php 
LearningLocker::roles()->get();
```
<br>

Get a single Learning Locker® role with a role's `$id`.
```php 
LearningLocker::role($id)->get();
```
<br>

Delete a single Learning Locker® role with a role's `$id`.
```php 
LearningLocker::role($id)->delete();
```
<br>

Create a single Learning Locker® role with an array of `$data`.
```php 
LearningLocker::role()->create($data);
```
<br>

Update a single Learning Locker® role with a role's `$id` and an array of `$data`.
```php 
LearningLocker::role($id)->update($data);
```
<br><br>


<h2>Data Structure</h2>

<a href="https://docs.learninglocker.net/http-roles/" target="_blank">Learning Locker® Roles Documentation</a>
<br>
<p>You can use an array when updating or creating a Learning Locker® Clients</p>


<details><summary>Role Example</summary>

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

</details>

<details><summary>Role Model</summary>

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

</details>


<details><summary>Organisation Scopes</summary>

<p>An organisation scope is a scope that is applied to a user per organisation. Available scopes:</p>
<br>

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
</details>
