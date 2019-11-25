<p>Holds records of exports.</p>

It is accessible through the following HTTP interfaces:
* <a href="https://docs.learninglocker.net/http-rest/">REST HTTP Interface</a> via `http://www.example.org/api/v2/download`.
<br>

Get all the Learning Locker® downloads.
```php 
LearningLocker::downloads()->get();
```
<br>

Get a single Learning Locker® download with the download's `$id`.
```php 
LearningLocker::download($id)->get();
```
<br>

Delete a single Learning Locker® download by the download `$id`.
```php 
LearningLocker::download($id)->delete();
```
<br>

Create a single Learning Locker® download with an array of `$data`.
```php 
LearningLocker::download()->create($data);
```
<br>

Update a single Learning Locker® download with a download's `$id` and an array of `$data`.
```php 
LearningLocker::download($id)->update($data);
```
<br><br>

<h2>Data Structures</h2>

[Learning Locker® Downloads Documentation](https://docs.learninglocker.net/http-downloads/)

<p>You can use either an object or an array when updating or creating a Learning Locker® Downloads</p>

<details><summary>Download Example</summary>

```php
[
  "url" => "/api/downloadexport/5915be242c3a240fb40801e4.csv",
  "time" => "2017-05-12T13:52:36.995Z",
  "organisation" => $org_id,
  "name" => "Example Download",
  "upload" => [
    "createdAt" => "2017-05-12T13:52:37.016Z",
    "updatedAt" => "2017-05-12T13:52:37.070Z",
    "mime" => "text/csv",
    "key" => "downloads/1494597156987.csv",
    "repo" => "local"
  ],
  "isReady" => true
]
```

</details>

<details><summary>Download Model</summary>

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

</details>
