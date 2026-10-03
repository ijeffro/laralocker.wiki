<p>Represents a unique identifier for a person. Statements that use these identifiers are linked to the persona that the identifier belongs to.</p>

It is accessible through the following HTTP interfaces:
* <a href="https://docs.learninglocker.net/http-rest/">REST HTTP Interface</a> via `http://www.example.org/api/v2/personaIdentifier`
* <a href="https://docs.learninglocker.net/http-persona-identifiers/#upsert-http-interface">Upsert HTTP Interface</a> via `http://www.example.org/api/v2/personaIdentifier/upsert`
<br>


Get all the Learning Locker® persona identifiers.
```php 
LearningLocker::personaIdentifiers()->get();
```
<br>

Get a single Learning Locker® persona identifier with an identifier's `$id`.
```php 
LearningLocker::personaIdentifier($id)->get();
```
<br>

Delete a single Learning Locker® persona identifier with an identifier's `$id`.
```php 
LearningLocker::personaIdentifier($id)->delete();
```
<br>

Update a single Learning Locker® persona identifier with an identifier's `$id` and an array of `$data`.
```php 
LearningLocker::personaIdentifier($id)->update($data);
```
<br>

Find the identifier with this ifi, or create it for the persona with this `$id`.
```php
LearningLocker::personaIdentifiers()->upsert(['key' => 'mbox', 'value' => 'mailto:user@example.org'], $id);
```
<br>

Create a single Learning Locker® persona identifier with an array of `$data`.
```php
LearningLocker::personaIdentifier()->create($data);
```
<br>

Create an account persona identifier for the persona with this `$id`.
```php
LearningLocker::personaIdentifier()->create([
  "persona" => $id,
  "ifi" => [
    "key" => "account",
    "value" => [
      "homePage" => "https://www.example.com",
      "name" => "example-user",
    ],
  ],
]);
```
<br>

Create a mbox sha1sum persona identifier for the persona with this `$id`.
```php
LearningLocker::personaIdentifier()->create([
  "persona" => $id,
  "ifi" => [
    "key" => "mbox_sha1sum",
    "value" => sha1('mailto:user@example.org'),
  ],
]);
```
<br>

Create a mbox persona identifier for the persona with this `$id`.
```php
LearningLocker::personaIdentifier()->create([
  "persona" => $id,
  "ifi" => [
    "key" => "mbox",
    "value" => 'mailto:user@example.org',
  ],
]);
```
<br>

Create a openId persona identifier for the persona with this `$id`.
```php
LearningLocker::personaIdentifier()->create([
  "persona" => $id,
  "ifi" => [
    "key" => "openid",
    "value" => 'http://www.example.org/example-user',
  ],
]);
```

<br><br>


<h2>Data Structure</h2>

<a href="https://docs.learninglocker.net/http-persona-attributes/" target="_blank">Learning Locker® Persona Identifiers Documentation</a>
<br>
<p>You can use an array when updating or creating a Learning Locker® Persona Identifiers</p>


<details><summary>Persona Identifier Example</summary>
<br>

You can select the persona via the data array `'persona' => '59c1219936229d4ce9634603'`.

<h3>Account Persona Attribute</h3>

```php
[
  'organisation' => '59c1219936229d4ce9634602',
  'persona' => '59c1219936229d4ce9634603',
  'ifi' => [
    'key' => 'account',
    'value' => [
      'homePage' => 'http://www.example.org',
      'name' => 'example-user',
    ],
  ],
]
```
<br>

<h3>Mbox Persona Attribute</h3>

```php
[
  'organisation' => '59c1219936229d4ce9634602',
  'persona' => '59c1219936229d4ce9634603',
  'ifi' => [
    'key' => 'mbox',
    'value' => 'mailto:user@example.org',
  ],
]
```
<br>

<h3>Mbox Sha1sum Persona Attribute</h3>

```php
[
  'organisation' => '59c1219936229d4ce9634602',
  'persona' => '59c1219936229d4ce9634603',
  'ifi' => [
    'key' => 'mbox_sha1sum',
    'value' => sha1('mailto:user@example.org'),
  ],
]
```
<br>

<h3>OpenID Persona Attribute</h3>

```php
[
  'organisation' => '59c1219936229d4ce9634602',
  'persona' => '59c1219936229d4ce9634603',
  'ifi' => [
    'key' => 'openid',
    'value' => 'http://www.example.org/example-user',
  ],
]
```

</details>

<details><summary>Persona Identifier Model</summary>
<br>

<h3>Account Persona Attribute</h3>

```json
{
  "_id" : "59c1219936229d4ce9634601",
  "organisation" : "59c1219936229d4ce9634602",
  "persona": "59c1219936229d4ce9634603",
  "ifi": {
    "key": "account",
    "value": {
      "homePage": "http://www.example.org",
      "name": "example-user"
    }
  }
}
```
<br>

<h3>Mbox Persona Attribute</h3>

```json
{
  "_id" : "59c1219936229d4ce9634601",
  "organisation" : "59c1219936229d4ce9634602",
  "persona": "59c1219936229d4ce9634603",
  "ifi": {
    "key": "mbox",
    "value": "mailto:user@example.org"
  }
}
```
<br>

<h3>Mbox Sha1sum Persona Attribute</h3>

```json
{
  "_id" : "59c1219936229d4ce9634601",
  "organisation" : "59c1219936229d4ce9634602",
  "persona": "59c1219936229d4ce9634603",
  "ifi": {
    "key": "mbox_sha1sum",
    "value": "cc1e39b02974c5d21e792d7febcaa6018bb6c574"
  }
}
```
<br>

<h3>OpenID Persona Attribute</h3>

```php
{
  "_id" : "59c1219936229d4ce9634601",
  "organisation" : "59c1219936229d4ce9634602",
  "persona": "59c1219936229d4ce9634603",
  "ifi": {
    "key": "openid",
    "value": "http://www.example.org/example-user"
  }
}
```

</details>