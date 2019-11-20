Get all the Learning Locker® statement forwarding.
```php 
LearningLocker::statement()->forwarding()->get();
```

Get a single Learning Locker® user by the user's `$id`.
```php 
LearningLocker::statement($id)->forwarding()->get();
```

Delete a single Learning Locker® user by the user's `$id`.
```php 
LearningLocker::statement($id)->forwarding()->delete();
```

Create a single Learning Locker® user by the user's `$id`.
```php 
LearningLocker::statement()->forwarding()->create($data);
```

<h2>Data Structure</h2>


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