<p>Visualisation configuration.</p>

It is accessible through the following HTTP interfaces:
* <a href="https://docs.learninglocker.net/http-rest/">REST HTTP Interface</a> via `http://www.example.org/api/v2/visualisation`.
<br>

Get all the Learning Locker® visualisations.
```php 
LearningLocker::visualisations()->get();
```
<br>

Get a single Learning Locker® visualisation by a visualisations's `$id`.
```php 
LearningLocker::visualisation($id)->get();
```
<br>

Delete a single Learning Locker® visualisation with a visualisations's `$id`.
```php 
LearningLocker::visualisation($id)->delete();
```
<br>

Create a single Learning Locker® visualisation with an array of `$data`.
```php 
LearningLocker::visualisation()->create($data);
```
<br>

Update a single Learning Locker® visualisation with a visualisation's `$id` and with an array of `$data`.
```php 
LearningLocker::visualisation($id)->update($data);
```
<br><br>

<h2>Data Structure</h2>

<a href="https://docs.learninglocker.net/http-visualisations/" target="_blank">Learning Locker® Visualisations Documentation</a>
<br>
<p>You can use an array when updating or creating a Learning Locker® Visualisations</p>

<details><summary>Visualisation Example</summary>

```php
[
  "createdAt" => "2017-09-19T13:13:09.312Z",
  "updatedAt" => "2017-09-19T13:22:00.404Z",
  "owner" => "59c1087dfd869741959c5702",
  "axes" => "{}",
  "organisation" => "59c1087dfd869741959c5703",
  "isPublic" => false,
  "previewPeriod" => "LAST_7_DAYS",
  "filters" => [
    "{\"color\":\"#1e8bc3\"}"
  ],
  "chart" => "LINE",
  "stacked" => true,
  "axesoperator" => "uniqueCount",
  "axesvalue" => "{\"optionKey\":\"statements\",\"searchString\":\"Statements\"}",
  "type" => "COUNTER",
  "description" => "Example Visualisation"
]
```

</details>

<details><summary>Visualisation Model</summary>

```json
{
  "_id" : "59c1087dfd869741959c5701",
  "createdAt" : "2017-09-19T13:13:09.312Z",
  "updatedAt" : "2017-09-19T13:22:00.404Z",
  "owner" : "59c1087dfd869741959c5702",
  "axes" : "{}",
  "organisation" : "59c1087dfd869741959c5703",
  "isPublic" : false,
  "previewPeriod" : "LAST_7_DAYS",
  "filters" : [
    "{\"color\":\"#1e8bc3\"}"
  ],
  "chart" : "LINE",
  "stacked" : true,
  "axesoperator" : "uniqueCount",
  "axesvalue" : "{\"optionKey\":\"statements\",\"searchString\":\"Statements\"}",
  "type" : "COUNTER",
  "description" : "Example Visualisation"
}
```
</details>