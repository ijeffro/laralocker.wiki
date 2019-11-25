Get all the Learning Locker® Persona Imports.
```php 
LearningLocker::persona()->imports()->get();

LearningLocker::personaImports()->get();
```
<br>


Get a single Learning Locker® Persona Identifier by a Identifier's `$id`.
```php 
LearningLocker::persona()->imports($id)->get();

LearningLocker::personaImports($id)->get();
```
<br>

Update a single Learning Locker® Persona Identifier by a Identifier's `$id` and `$data`.
```php 
LearningLocker::persona()->imports($id)->update($data);

LearningLocker::personaImports($id)->update($data);
```
<br>

Delete a single Learning Locker® Persona Identifier by the Persona Identifier's `$id`.
```php 
LearningLocker::persona()->imports($id)->delete();

LearningLocker::personaImports($id)->delete();
```
<br>

Create a single Learning Locker® Persona Identifier by the Persona Identifier's `$id`.
```php 
LearningLocker::persona()->imports()->create($data);

LearningLocker::personaImports()->create($data);
```
<br>

<h2>Data Structure</h2>

[Learning Locker® Persona Imports Documentation](https://docs.learninglocker.net/http-persona-importss/)

<p>You can use either an object or an array when updating or creating a Learning Locker® Organisation</p>

<details><summary>Example Object</summary>
<p>

```json
{
  "_id" : "59c1219936229d4ce9634601",
  "organisation" : "59c1219936229d4ce9634602",
  "owner": "59c1219936229d4ce9634603",
  "title": "Example Persona Import",
  "csvHeaders": ["Full Name", "Moodle User ID", "Moodle Home Page", "Age"],
  "structure": {
    "Full Name": {
      "columnName": "Full Name",
      "columnType": "COLUMN_NAME",
      "relatedColumn": "",
      "primary": null
    },
    "Moodle User ID": {
      "columnName": "Moodle User ID",
      "columnType": "COLUMN_ACCOUNT_VALUE",
      "relatedColumn": "Moodle Home Page",
      "primary": null
    },
    "Moodle Home Page": {
      "columnName": "Moodle Home Page",
      "columnType": "COLUMN_ACCOUNT_KEY",
      "relatedColumn": "Moodle User ID",
      "primary": 1
    },
    "Age": {
      "columnName": "Age",
      "columnType": "COLUMN_ATTRIBUTE_DATA",
      "relatedColumn": "",
      "primary": null
    }
  }
}
```
</p>
</details>

<details><summary>Example Array</summary>
<p>

```php

```

</p>
</details>