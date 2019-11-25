<p>A persona represents a person with many identifiers and attributes across systems.</p>

It is accessible through the following HTTP interfaces:
* <a href="https://docs.learninglocker.net/http-rest/">REST HTTP Interface</a> via `http://www.example.org/api/v2/persona`.
<br>

Get all the Learning Locker® personas.
```php 
LearningLocker::personas()->get();
```
<br>

Get a single Learning Locker® persona by the personas's `$id`.
```php 
LearningLocker::persona($id)->get();
```
<br>

Delete a single Learning Locker® download by the download `$id`.
```php 
LearningLocker::persona($id)->delete();
```
<br>

Create a single Learning Locker®  with an array of`$data`.
```php 
LearningLocker::persona()->create($data);
```
<br>

Update a single Learning Locker® persona with a personas's `$id` and an array of `$data`.
```php 
LearningLocker::persona($id)->update($data);
```
<br><br>


<h2>Data Structure</h2>

<a href="https://docs.learninglocker.net/http-personas/" target="_blank">Learning Locker® Persona Documentation</a>
<br>
<p>You can use an array when updating or creating a Learning Locker® Personas</p>


<details><summary>Persona Example</summary>

```php
[
  "_id" => "59c1219936229d4ce9634601",
  "organisation" => "59c1219936229d4ce9634602",
  "name" => "Example Persona",
]
```

</details>

<details><summary>Persona Model</summary>

```json
{
  "_id" : "59c1219936229d4ce9634601",
  "organisation" : "59c1219936229d4ce9634602",
  "name" : "Example Persona",
}

```

</details>