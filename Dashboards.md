<p>Details of dashboards.</p>

It is accessible through the following HTTP interfaces:
* REST HTTP Interface via `http://www.example.org/api/v2/dashboard`.
<br>

Get all the Learning Locker® dashboards.

```php 
LearningLocker::dashboards()->get();
```
<br>

Get a single Learning Locker® dashboard with a dashboard's `$id`.
```php 
LearningLocker::dashboard($id)->get();
```
<br>

Delete a single Learning Locker® dashboard with a dashboard's `$id`.
```php 
LearningLocker::dashboard($id)->delete();
```
<br>

Create a single Learning Locker® dashboard with an array of `$data`.
```php 
LearningLocker::dashboard()->create($data);
```
<br>

Update a single Learning Locker® dashboard with a dashboard's `$id` and an array of `$data`.
```php 
LearningLocker::dashboard($id)->update($data);
```
<br><br>


<h2>Data Structures</h2>

<a href="https://docs.learninglocker.net/http-dashboards/" target="_blank">Learning Locker® Dashboards Documentation</a>
<p>You can use object or an array when updating or creating a Learning Locker® Dashboard</p>


<details><summary>Dashboard Example</summary>

```php
[
  "createdAt" => "2017-09-19T12:07:25.536Z",
  "updatedAt" => "2017-09-19T15:06:54.027Z",
  "email" => "example@example.org",
  "password" => "password",
  "authLockoutExpiry" => null,
  "authFailedAttempts" => 0,
  "authLastAttempt" => "2017-09-19T15:06:54.020Z",
  "passwordHistory" => [
    [
      "date" => "2017-09-19T12:07:25.505Z",
      "hash" => "aaa",
      "_id" => "59c2371c16bc715f83c34502"
    ],
    [
      "date" => "2017-09-19T12:47:34.093Z",
      "hash" => "aaa",
      "_id" => "59c2371c16bc715f83c34503"
    ]
  ],
  "resetTokens" => [ ],
  "verified" => true,
  "scopes" => [
    "site_admin"
  ],
  "settings" => [
    "CONFIRM_BEFORE_DELETE" => true
  ],
  "ownerOrganisationSettings" => [
    "PASSWORD_CUSTOM_MESSAGE" => null,
    "PASSWORD_CUSTOM_REGEX" => null,
    "PASSWORD_USE_CUSTOM_REGEX" => false,
    "PASSWORD_REQUIRE_NUMBER" => true,
    "PASSWORD_REQUIRE_ALPHA" => true,
    "PASSWORD_MIN_LENGTH" => 8,
    "PASSWORD_HISTORY_TOTAL" => 3,
    "PASSWORD_HISTORY_CHECK" => true,
    "LOCKOUT_SECONDS" => 1800,
    "LOCKOUT_ATTEMPS" => 5,
    "LOCKOUT_ENABLED" => true
  ],
  "organisationSettings" => [
    [
      "organisation" => "59c2371c16bc715f83c34504",
      "_id" => "59c2371c16bc715f83c34504",
      "filter" => "{}",
      "roles" => [ ],
      "scopes" => [
        "all"
      ]
    ]
  ],
  "organisations" => [
    "5ad46ce148bf15017ea3b959",
    "59c2371c16bc715f83c34506",
    "59c2371c16bc715f83c34507"
  ],
  "ownerOrganisation" => "59c2371c16bc715f83c34504"
];
```

</details>


<details><summary>Dashboard Model</summary>

```json
{
  "_id" : "59c2371c16bc715f83c3450c",
  "createdAt" : "2017-04-28T09:03:57.332Z",
  "updatedAt" : "2017-05-18T12:55:24.430Z",
  "owner" : "59c2371c16bc715f83c34509",
  "title" : "Example Dashboard",
  "organisation" : "59c2371c16bc715f83c34507",
  "visibility" : "NOWHERE",
  "widgets" : [
    {
      "title" : "Example Widget",
      "_id" : "59c2371c16bc715f83c3450a",
      "h" : 4,
      "w" : 4,
      "y" : 0,
      "x" : 0,
      "visualisation" : "59c2371c16bc715f83c3450b"
    }
  ],
  "filter" : "{}",
  "public" : false,
  "isPublic" : true
}
```

</details>