Get all the Learning Locker® downloads.
```php 
LearningLocker::downloads()->get();
```
<br>

Get a single Learning Locker® download by the download's `$id`.
```php 
LearningLocker::download($id)->get();
```
<br>

Delete a single Learning Locker® download by the download `$id`.
```php 
LearningLocker::download($id)->delete();
```
<br>

Update a single Learning Locker® download by a download's `$id` and `$data`.
```php 
LearningLocker::download($id)->update($data);
```
<br>

Create a single Learning Locker® download by the download `$id`.
```php 
LearningLocker::download()->create($data);
```
<br>


<h2>Data Structures</h2>

[Learning Locker® Downloads Documentation](https://docs.learninglocker.net/http-downloads/)

<p>You can use either an object or an array when updating or creating a Learning Locker® User</p>

<details><summary>Example Object</summary>
<p>

```json
{
  "_id" : "59c2371c16bc715f83c3450d",
  "url" : "/api/downloadexport/5915be242c3a240fb40801e4.csv",
  "time" : "2017-05-12T13:52:36.995Z",
  "organisation" : "59c2371c16bc715f83c3450e",
  "name" : "Example Download",
  "upload" : {
    "createdAt" : "2017-05-12T13:52:37.016Z",
    "updatedAt" : "2017-05-12T13:52:37.070Z",
    "mime" : "text/csv",
    "key" : "downloads/1494597156987.csv",
    "repo" : "local"
  },
  "isReady" : true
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
