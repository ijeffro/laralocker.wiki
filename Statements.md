<p>Statements hold the xAPI records stored in Learning Locker.</p>

It is accessible through the following HTTP interfaces:
* <a href="https://docs.learninglocker.net/http-statements/">xAPI HTTP Interface</a> via `http://www.example.org/data/xAPI/statements`, for sending and reading statements.
* <a href="https://docs.learninglocker.net/http-rest/">REST HTTP Interface</a> via `http://www.example.org/api/v2/statement`, for reading and deleting what is stored.

Learning Locker refuses to create or change statements through the REST interface (405). They go in through xAPI, so `create()` and `update()` throw here. To build statements fluently, see [[xAPI Statements|xAPI-Statements]].
<br>

Send one statement, or a batch, through xAPI. Returns the statement ids.
```php
LearningLocker::statements()->send($statement);
LearningLocker::statements()->send([$statement, $anotherStatement]);
```
<br>

Get the stored statements, filtered with a MongoDB query (see [[Querying]]).
```php
LearningLocker::statements()
    ->where(['statement.verb.id' => 'http://adlnet.gov/expapi/verbs/completed'])
    ->sort(['timestamp' => -1])
    ->limit(10)
    ->get();
```
<br>

Get a single stored statement by its Learning Locker `_id`. This is not its xAPI id; for that, use `xAPI::statement($uuid)`.
```php
LearningLocker::statement($id)->get();
```
<br>

Delete a single stored statement by its `_id`. The instance must allow statement deletion (`ENABLE_STATEMENT_DELETION`).
```php
LearningLocker::statement($id)->delete();
```
<br><br>

<h2>Data Structure</h2>

<a href="https://docs.learninglocker.net/http-statements/" target="_blank">Learning Locker® Statements Documentation</a>

<details><summary>Statement Example</summary>

```php
[
  "actor" => [
    "objectType" => "Agent",
    "name" => "Jane Doe",
    "mbox" => "mailto:jane@example.com",
  ],
  "verb" => [
    "id" => "http://adlnet.gov/expapi/verbs/completed",
    "display" => ["en-GB" => "completed"],
  ],
  "object" => [
    "objectType" => "Activity",
    "id" => "https://example.com/courses/intro",
    "definition" => [
      "name" => ["en-GB" => "Introduction"],
      "type" => "http://adlnet.gov/expapi/activities/course",
    ],
  ],
  "result" => ["completion" => true, "success" => true],
  "timestamp" => "2026-10-03T12:00:00+00:00",
]
```

</details>

<details><summary>Stored Statement Model</summary>

```json
{
  "_id": "59c2371616bc715f83c34510",
  "lrs_id": "59c2371c16bc715f83c34508",
  "organisation": "59c2371c16bc715f83c34507",
  "client": "59c2371616bc715f83c34506",
  "active": true,
  "voided": false,
  "timestamp": "2026-10-03T12:00:00.000Z",
  "stored": "2026-10-03T12:00:01.000Z",
  "statement": {
    "id": "3f1a1c5e-0000-4000-8000-000000000001",
    "actor": { "objectType": "Agent", "name": "Jane Doe", "mbox": "mailto:jane@example.com" },
    "verb": { "id": "http://adlnet.gov/expapi/verbs/completed", "display": { "en-GB": "completed" } },
    "object": { "objectType": "Activity", "id": "https://example.com/courses/intro" }
  }
}
```
</details>
