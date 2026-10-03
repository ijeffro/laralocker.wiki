Every model on the management API (`/api/v2/…`) takes the same query methods. Learning Locker serves these models with [express-restify-mongoose](https://florianholzapfel.github.io/express-restify-mongoose/), so filters are MongoDB queries.

```php
LearningLocker::clients()
    ->where(['lrs_id' => $storeId])        // query, sent as JSON
    ->sort(['createdAt' => -1])            // sort, sent as JSON
    ->select(['_id', 'title', 'scopes'])   // only these fields
    ->populate(['lrs_id'])                 // expand references
    ->skip(20)
    ->limit(10)
    ->get();
```

| Method | Returns |
| --- | --- |
| `get(array $select = [])` | the list, or the document when the resource has an `_id` |
| `first()` | the first match, or `null` |
| `count()` | the number of matches |
| `create(array $data)` | the created document |
| `update(array $data)` | the updated document (`PATCH`) |
| `delete()` | `true` |

Each call to the facade starts a fresh resource, so filters never carry over to the next request.

## Paging large collections

`skip()` and `limit()` slow down on big collections. Learning Locker's cursor-based connection API (`/api/connection/{model}`) doesn't:

```php
$after = null;

do {
    $page = LearningLocker::personas()->where(['name' => ['$regex' => '^J']])->paginate(100, $after);

    foreach ($page['edges'] as $edge) {
        $persona = $edge['node'];
    }

    $after = $page['pageInfo']['endCursor'];
} while ($page['pageInfo']['hasNextPage']);
```

## Aggregation

Run a MongoDB pipeline over the organisation's statements (`/api/statements/aggregate`):

```php
LearningLocker::aggregate([
    ['$match' => ['statement.verb.id' => 'http://adlnet.gov/expapi/verbs/completed']],
    ['$group' => ['_id' => '$statement.object.id', 'count' => ['$sum' => 1]]],
    ['$sort' => ['count' => -1]],
    ['$limit' => 10],
], ['maxTimeMS' => 5000]);
```

The options are `cache`, `maxTimeMS` and `maxScan`.

## Other models

`LearningLocker::resource($model, $id = null)` reaches any `/api/v2` model without a dedicated method, for example Enterprise [[Journeys]]:

```php
LearningLocker::resource('journey')->where(['name' => 'Onboarding'])->first();
```

## Another Learning Locker client

```php
$other = LearningLocker::connect('https://other-lrs.example.com', $key, $secret);

$other->stores()->get();
```
