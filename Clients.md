<p>Details of a clients which will be accessing Learning Locker. It contains details for permissions, authenticating and storing the xapi request.</p>

It is accessible through the following HTTP interfaces:
* <a href="https://docs.learninglocker.net/http-rest/">REST HTTP Interface</a> via `http://www.example.org/api/v2/client`.

<br>

Get all the Learning Locker® clients.
```php 
LearningLocker::clients()->get();
```
<br>

Get a single Learning Locker® client with a client's `$id`.
```php 
LearningLocker::client($id)->get();
```
<br>

Delete a single Learning Locker® client with a client's `$id`.

```php 
LearningLocker::client($id)->delete();
```
<br>

Create a single Learning Locker® client with an array of `$data`.

```php 
LearningLocker::client()->create($data);
```
<br>

Update a single Learning Locker® client with a client's `$id` and an array of `$data`.

```php 
LearningLocker::client($id)->update($data);
```
<br><br>


<h2>Data Structure</h2>

<a href="https://docs.learninglocker.net/http-clients/" target="_blank">Learning Locker® Clients Documentation</a>
<br>
<p>You can use an array when updating or creating a Learning Locker® Clients</p>


<details><summary>Client Example</summary>

```php
[
  "createdAt" =>  "2017-09-20T09:40:44.962Z",
  "updatedAt" =>  "2017-09-20T09:40:58.376Z",
  "organisation" =>  "59c2371c16bc715f83c34507", // Identified by client key and secret
  "lrs_id" =>  "59c2371c16bc715f83c34508",
  "title" =>  "Example Client",
  "scopes" =>  [
    "xapi/all",
    "all"
  ],
  "isTrusted" =>  true,
  "authority" =>  "{\"objectType\":\"Agent\",\"name\":\"NewClient\",\"mbox\":\"mailto:hello@learninglocker.net\"}",
  "api" =>  [
    "basic_secret" =>  "aaa",
    "basic_key" =>  "bbb"
  ]
]
```

</details>

<details><summary>Client Model</summary>

```json
{
  "_id" : "59c2371616bc715f83c34506",
  "createdAt" : "2017-09-20T09:40:44.962Z",
  "updatedAt" : "2017-09-20T09:40:58.376Z",
  "organisation" : "59c2371c16bc715f83c34507",
  "lrs_id" : "59c2371c16bc715f83c34508",
  "title" : "Example Client",
  "scopes" : [
    "xapi/all",
    "all"
  ],
  "isTrusted" : true,
  "authority" : "{\"objectType\":\"Agent\",\"name\":\"New Client\",\"mbox\":\"mailto:hello@learninglocker.net\"}",
  "api" : {
    "basic_secret" : "aaa",
    "basic_key" : "bbb"
  }
}
```
</details>