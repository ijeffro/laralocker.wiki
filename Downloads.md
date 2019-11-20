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

<h2>Data Structure</h2>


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