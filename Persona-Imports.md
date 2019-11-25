<p>Represents a CSV import (typically from a HR system) containing <a href="href="https://github.com/ijeffro/laralocker/wiki/Persona-Identifiers">persona identifiers</a> and their <a href="https://github.com/ijeffro/laralocker/wiki/Persona-Attributes">attributes</a>.</p>

It is accessible through the following HTTP interfaces:
* <a href="https://docs.learninglocker.net/http-rest/">REST HTTP Interface</a> via - `http://www.example.org/api/v2/personasImport`.
<br>

<p>To import a CSV via the API, you need to make the three requests below in order.</p>

1. Create the persona import model via the <a href="https://docs.learninglocker.net/http-rest/">REST HTTP Interface</a>.
2. Upload the CSV via the <a href="https://docs.learninglocker.net/http-persona-imports/#upload-http-interface">Upload HTTP Interface</a>.
3. Process the persona import model via the <a href="https://docs.learninglocker.net/http-persona-imports/#process-http-interface">Process HTTP interface</a>.
<br>

Get all the Learning Locker® persona imports.
```php 
  LearningLocker::personaImports()->get();
```
<br>

Get a single Learning Locker® persona import with a persona import `$id`.
```php 
LearningLocker::personaImport($id)->get();
```
<br>

Delete a single Learning Locker® persona import with a persona import's `$id`.
```php 
LearningLocker::personaImport($id)->delete();
```
<br>

Create a single Learning Locker® persona import with an array of `$data`.
```php 
LearningLocker::personaImport()->create($data);
```
<br>

Update a single Learning Locker® persona import with a persona import's `$id` and an array of `$data`.
```php 
LearningLocker::personaImport($id)->update($data);
```
<br>


<h2>Data Structure</h2>

<a href="https://docs.learninglocker.net/http-persona-imports/" target="_blank">Learning Locker® Persona Imports Documentation</a>
<br>
<p>You can use an array when updating or creating a Learning Locker® Persona Imports</p>

<details><summary>Persona Import Example</summary>

```php
[
  'organisation' => '59c1219936229d4ce9634602',
  'owner' => '59c1219936229d4ce9634603',
  'title' => 'Example Persona Import',
  'csvHeaders' => [
    0 => 'Full Name',
    1 => 'Moodle User ID',
    2 => 'Moodle Home Page',
    3 => 'Age',
  ],
  'structure' => [
    'Full Name' => [
      'columnName' => 'Full Name',
      'columnType' => 'COLUMN_NAME',
      'relatedColumn' => '',
      'primary' => NULL,
    ],
    'Moodle User ID' => [
      'columnName' => 'Moodle User ID',
      'columnType' => 'COLUMN_ACCOUNT_VALUE',
      'relatedColumn' => 'Moodle Home Page',
      'primary' => NULL,
    ],
    'Moodle Home Page' => [
      'columnName' => 'Moodle Home Page',
      'columnType' => 'COLUMN_ACCOUNT_KEY',
      'relatedColumn' => 'Moodle User ID',
      'primary' => 1,
    ],
    'Age' => [
      'columnName' => 'Age',
      'columnType' => 'COLUMN_ATTRIBUTE_DATA',
      'relatedColumn' => '',
      'primary' => NULL,
    ],
  ],
]
```

</details>

<details><summary>Persona Import Model</summary>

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

</details>
