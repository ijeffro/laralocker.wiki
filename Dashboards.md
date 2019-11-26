<p>Details of dashboards.</p>

It is accessible through the following HTTP interfaces:
* <a href="https://docs.learninglocker.net/http-rest/">REST HTTP Interface</a> via `http://www.example.org/api/v2/dashboard`.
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
  "createdAt" => "2017-04-28T09:03:57.332Z",
  "updatedAt" => "2017-05-18T12:55:24.430Z",
  "owner" => "59c2371c16bc715f83c34509",
  "title" => "Example Dashboard",
  "organisation" => "59c2371c16bc715f83c34507",
  "visibility" => "NOWHERE",
  "widgets" => [
    [
      "title" => "Example Widget",
      "_id" => "59c2371c16bc715f83c3450a",
      "h" => 4,
      "w" => 4,
      "y" => 0,
      "x" => 0,
      "visualisation" => "59c2371c16bc715f83c3450b"
    ]
  ],
  "filter" => "{}",
  "public" => false,
  "isPublic" => true
]
```

_Please note that an `organisation id` is obtained via the client's key a secret unless otherwise specified in the request payload._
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