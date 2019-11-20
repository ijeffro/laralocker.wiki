Get all the Learning Locker® dashboards.
```php 
LearningLocker::dashboards()->get();
```
<br>

Get a single Learning Locker® dashboard by a dashboard's `$id`.
```php 
LearningLocker::dashboard($id)->get();
```
<br>

Update a single Learning Locker® client by a client's `$id` and update `$data`.
```php 
LearningLocker::dashboard($id)->update($data);
```
<br>

Delete a single Learning Locker® dashboard by a dashboard's `$id`.
```php 
LearningLocker::dashboard($id)->delete();
```
<br>

Create a single Learning Locker® dashboard by a dashboard's `$id`.
```php 
LearningLocker::dashboard()->create($data);
```
<br>

<h2>Data Structure</h2>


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