Represents an attribute of a [persona](https://github.com/ijeffro/laralocker/wiki/Personas).

It is accessible through the following HTTP interfaces:
* <a href="https://docs.learninglocker.net/http-rest/">REST HTTP Interface</a> via `http://www.example.org/api/v2/personaattribute`.
<br>

Get all the Learning Locker® persona attributes.
```php 
LearningLocker::personaAttributes()->get();
```
<br>

Get a single Learning Locker® persona attribute with a persona attribute's `$id`.
```php 
LearningLocker::personaAttribute($id)->get();
```
<br>

Delete a single Learning Locker® persona attribute with a persoana attribute's `$id`.
```php 
LearningLocker::personaAttribute($id)->delete();
```
<br>

Create a single Learning Locker® persona attribute with an array of `$data`.
```php 
LearningLocker::personaAttribute()->create($data);
```
<br>

Update a single Learning Locker® persona attribute with an persoan attribute's `$id` and an array of `$data`.
```php 
LearningLocker::personaAttribute($id)->update($data);
```
<br><br>


<h2>Data Structure</h2>

<a href="https://docs.learninglocker.net/http-persona-attributes/" target="_blank">Learning Locker® Persona Attributes Documentation</a>
<br>
<p>You can use an array when updating or creating a Learning Locker® Persona Attributes</p>

<details><summary>Persona Attribute Example</summary>

```php
[
  'organisation' => '59c1219936229d4ce9634602',
  'personaId' => '59c1219936229d4ce9634603',
  'key' => 'hair-colour',
  'value' => 'brown',
]
```

</details>

<details><summary>Persona Attribute Model</summary>

```json
{
  "_id" : "59c1219936229d4ce9634601",
  "organisation" : "59c1219936229d4ce9634602",
  "personaId": "59c1219936229d4ce9634603",
  "key": "hair-colour",
  "value": "brown"
}
```

</details>
