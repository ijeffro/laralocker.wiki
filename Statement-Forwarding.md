<p>Details of a statement forwarding configuration.</p>

It is accessible through the following HTTP interfaces:
* <a href="https://docs.learninglocker.net/http-rest/">REST HTTP Interface</a> via `http://www.example.org/api/v2/statementforwarding`.
<br>

Get all the Learning Locker® statement forwarding.
```php 
LearningLocker::statementForwarding()->get();
```
<br>

Get a single Learning Locker® statement forwarding with a statement forwarding's `$id`.
```php 
LearningLocker::statementForwarding($id)->get();
```
<br>

Delete a single Learning Locker® statement forwarding with a statement forwarding's `$id`.
```php 
LearningLocker::statementForwarding($id)->delete();
```
<br>

Create a single Learning Locker® statement forwarding with an array of `$data`.
```php 
LearningLocker::statementForwarding()->create($data);
```
<br>

Update a single Learning Locker® statement forwarding with statement forwarding's `$id` and an array of `$data`.
```php 
LearningLocker::statementForwarding($id)->update($data);
```
<br><br>


<h2>Data Structure</h2>

<a href="https://docs.learninglocker.net/http-statement-forwarding/" target="_blank">Learning Locker® Statement Forwarding Documentation</a>
<br>
<p>You can use an array when updating or creating a Learning Locker® Statement Forwarding</p>


<details><summary>Statement Forwarding Example</summary>

```php
[
  "createdAt" => "2017-09-25T09:50:03.880Z",
  "updatedAt" => "2017-11-06T14:07:27.212Z",
  "owner" => "59198183d8ea540933227030",
  "query" => "{}",
  "organisation" => "59c209c4ad95fd50960c0362",
  "isPublic" => false,
  "configuration" => [
    "authType" => "no auth",
    "protocol" => "https",
    "url" => "example.org/endpoint",
    "maxRetries" => 10,
    "headers" => "{\"Test-Header-Key\":\"Test-Header-Value\"}",
    "secret" => "Dave"
  ],
  "__v" => 0,
  "active" => true,
  "description" => "Updated Statement forwarder"
]
```

</details>

<details><summary>Statement Forwarding Model</summary>

```json
{
  "_id" : "59c8d14b0d82b3864a450604",
  "createdAt" : "2017-09-25T09:50:03.880Z",
  "updatedAt" : "2017-11-06T14:07:27.212Z",
  "owner" : "59198183d8ea540933227030",
  "query" : "{}",
  "organisation" : "59c209c4ad95fd50960c0362",
  "isPublic" : false,
  "configuration" : {
      "authType" : "no auth",
      "protocol" : "https",
      "url" : "example.org/endpoint",
      "maxRetries" : 10,
      "headers" : "{\"Test-Header-Key\":\"Test-Header-Value\"}",
      "secret" : "Dave"
  },
  "__v" : 0,
  "active" : true,
  "description" : "Statement forwarder"
}
```
</details>