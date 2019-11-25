Get all the Learning Locker® exports.
```php 
LearningLocker::exports()->get();
```
<br>

Get a single Learning Locker® export by the export's `$id`.
```php 
LearningLocker::export($id)->get();
```
<br>

Delete a single Learning Locker® export by the export's `$id`.
```php 
LearningLocker::export($id)->delete();
```
<br>

Update a single Learning Locker® export by a export's `$id` and `$data`.
```php 
LearningLocker::export($id)->update($data);
```
<br>

Create a single Learning Locker® export by the export's `$id`.
```php 
LearningLocker::export()->create($data);
```
<br>


<h2>Data Structures</h2>

[Learning Locker® Exports Documentation](https://docs.learninglocker.net/http-exports/)

<p>You can use either an object or an array when updating or creating a Learning Locker® User</p>

<details><summary>Example Object</summary>
<p>


```json
{
  "_id" : "59c2371c16bc715f83c34501",
  "name" : "Example Export",
  "organisation" : "59c2371c16bc715f83c34502",
  "downloads" : [ ],
  "rawMode" : false,
  "projections" : [
    "{\"_id\":1,\"version\":\"$statement.version\"}"
  ]
}
```
</p>
</details>

<details><summary>Example Array</summary>
<p>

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

</p>
</details>