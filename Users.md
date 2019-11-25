<p>A user of learning locker.</p>

It is accessible through the following HTTP interfaces:
* <a href="https://docs.learninglocker.net/http-rest/">REST HTTP Interface</a> via `http://www.example.org/api/v2/user`.
<br>

Get all the Learning Locker® users.
```php 
LearningLocker::users()->get();
```
<br>

Get a single Learning Locker® user with a user's `$id`.
```php 
LearningLocker::user($id)->get();
```
<br>

Delete a single Learning Locker® user with a user's `$id`.
```php 
LearningLocker::user($id)->delete();
```
<br>

Create a single Learning Locker® user with a user's `$id`.
```php 
LearningLocker::user()->create($data);
```
<br>

Update a single Learning Locker® user with a user's `$id` and an array of `$data`.
```php 
LearningLocker::user($id)->update($data);
```
<br><br>


<h2>Data Structures</h2>

<a href="https://docs.learninglocker.net/http-users/" target="_blank">Learning Locker® Users Documentation</a>
<br>
<p>You can use an array when updating or creating a Learning Locker® User</p>

<details><summary>User Example</summary>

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

<details><summary>User Model</summary>

```json
{
  "_id" : "59c2371c16bc715f83c34501",
  "createdAt" : "2017-09-19T12:07:25.536Z",
  "updatedAt" : "2017-09-19T15:06:54.027Z",
  "email" : "example@example.org",
  "password" : "aaa",
  "authLockoutExpiry" : null,
  "authFailedAttempts" : 0,
  "authLastAttempt" : "2017-09-19T15:06:54.020Z",
  "passwordHistory" : [
    {
      "date" : "2017-09-19T12:07:25.505Z",
      "hash" : "aaa",
      "_id" : "59c2371c16bc715f83c34502"
    },
    {
      "date" : "2017-09-19T12:47:34.093Z",
      "hash" : "bbb",
      "_id" : "59c2371c16bc715f83c34503"
    }
  ],
  "resetTokens" : [ ],
  "verified" : true,
  "scopes" : [
    "site_admin"
  ],
  "settings" : {
    "CONFIRM_BEFORE_DELETE" : true
  },
  "ownerOrganisationSettings" : {
    "PASSWORD_CUSTOM_MESSAGE" : null,
    "PASSWORD_CUSTOM_REGEX" : null,
    "PASSWORD_USE_CUSTOM_REGEX" : false,
    "PASSWORD_REQUIRE_NUMBER" : true,
    "PASSWORD_REQUIRE_ALPHA" : true,
    "PASSWORD_MIN_LENGTH" : 8,
    "PASSWORD_HISTORY_TOTAL" : 3,
    "PASSWORD_HISTORY_CHECK" : true,
    "LOCKOUT_SECONDS" : 1800,
    "LOCKOUT_ATTEMPS" : 5,
    "LOCKOUT_ENABLED" : true
  },
  "organisationSettings" : [
    {
      "organisation" : "59c2371c16bc715f83c34504",
      "_id" : "59c2371c16bc715f83c34505",
      "filter" : "{}",
      "roles" : [ ],
      "scopes" : [
        "all"
      ]
    }
  ],
  "organisations" : [
    "59c2371c16bc715f83c34504",
    "59c2371c16bc715f83c34506",
    "59c2371c16bc715f83c34507"
  ],
  "ownerOrganisation" : "59c2371c16bc715f83c34504"
}
```

</details>