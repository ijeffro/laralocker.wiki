<h1>Clients</h1>
<a href="https://docs.learninglocker.net/http-clients/" target="blank">Client Documentation</a>
<p>The Client allows you to access Learning Locker® via the REST interface. The model contains details for permissions, authenticating and storing the xapi request. The Client's key and secret identifies the Client's organisation. You can request the Client model with the following example.</p>


<h4>Code Example</h4>
<p>Get all the Learning Locker® clients from a particular organisation.</p>

```php 
LearningLocker::clients()->get();
```

<p>Get a single Learning Locker® client by the client `$id`</p>

```php 
LearningLocker::client($id)->get();
```
<p>Delete a single Learning Locker® client by the client id</p>

```php 
LearningLocker::client($id)->delete();
```


<p>The request will return all the clients created by the Learning Locker® organisation. When requesting multiply clients from a Learning Locker® organisations the response will typically be structured in the following manner.</p>

```json
{
  {
    "_id" : "56f4282716bc715f83c34506",
    "createdAt" : "2017-09-20T09:40:44.962Z",
    "updatedAt" : "2017-09-20T09:40:58.376Z",
    "organisation" : "59c2371c16bc715f83c34507",
    "lrs_id" : "59c2371c16bc715f83c34508",
    "title" : "Curatr Client",
    "scopes" : [
      "xapi/all",
      "all"
    ],
    "isTrusted" : true,
    "authority" : "{\"objectType\":\"Agent\",\"name\":\"NewClient\",\"mbox\":\"mailto:hello@learninglocker.net\"}",
    "api" : {
      "basic_secret" : "aaa",
      "basic_key" : "bbb"
    }
  },
  {
    "_id" : "59c2371616bc715f83c34506",
    "createdAt" : "2017-09-20T09:40:44.962Z",
    "updatedAt" : "2017-09-20T09:40:58.376Z",
    "organisation" : "59c2371c16bc715f83c34507",
    "lrs_id" : "59c2371c16bc715f83c34508",
    "title" : "Headstream Client",
    "scopes" : [
      "xapi/all",
      "all"
    ],
    "isTrusted" : true,
    "authority" : "{\"objectType\":\"Agent\",\"name\":\"NewClient\",\"mbox\":\"mailto:hello@learninglocker.net\"}",
    "api" : {
      "basic_secret" : "aaa",
      "basic_key" : "bbb"
    }
  }
}
```
<p>A single client object might typically look something like this</p>


Get a Learning Locker® Client by `$id`.

```php 
LearningLocker::client($id)->get();
```
```php 
LearningLocker::clients()->get();
```

```php 
LearningLocker::clients()->get();
```
<p>A single client object might typically look something like this</p>

```json
{
  {
    "_id" : "56f4282716bc715f83c34506",
    "createdAt" : "2017-09-20T09:40:44.962Z",
    "updatedAt" : "2017-09-20T09:40:58.376Z",
    "organisation" : "59c2371c16bc715f83c34507",
    "lrs_id" : "59c2371c16bc715f83c34508",
    "title" : "Curatr Client",
    "scopes" : [
      "xapi/all",
      "all"
    ],
    "isTrusted" : true,
    "authority" : "{\"objectType\":\"Agent\",\"name\":\"NewClient\",\"mbox\":\"mailto:hello@learninglocker.net\"}",
    "api" : {
      "basic_secret" : "aaa",
      "basic_key" : "bbb"
    }
  },
  {
    "_id" : "59c2371616bc715f83c34506",
    "createdAt" : "2017-09-20T09:40:44.962Z",
    "updatedAt" : "2017-09-20T09:40:58.376Z",
    "organisation" : "59c2371c16bc715f83c34507",
    "lrs_id" : "59c2371c16bc715f83c34508",
    "title" : "Headstream Client",
    "scopes" : [
      "xapi/all",
      "all"
    ],
    "isTrusted" : true,
    "authority" : "{\"objectType\":\"Agent\",\"name\":\"NewClient\",\"mbox\":\"mailto:hello@learninglocker.net\"}",
    "api" : {
      "basic_secret" : "aaa",
      "basic_key" : "bbb"
    }
  }
}
```

<p>Create a new Learning Locker® Client by with `$data`</p>

```php 
LearningLocker::clients()->create($data);
```

<p>A single client object might typically look something like this</p>

```json
{
  "_id" : "59c2371616bc715f83c34506",
  "createdAt" : "2017-09-20T09:40:44.962Z",
  "updatedAt" : "2017-09-20T09:40:58.376Z",
  "organisation" : "59c2371c16bc715f83c34507",
  "lrs_id" : "59c2371c16bc715f83c34508",
  "title" : "Example Client",
  "scopes" : [
    "xapi/all",
    "all"
  ],
  "isTrusted" : true,
  "authority" : "{\"objectType\":\"Agent\",\"name\":\"NewClient\",\"mbox\":\"mailto:hello@learninglocker.net\"}",
  "api" : {
    "basic_secret" : "aaa",
    "basic_key" : "bbb"
  }
}
```



<p>The data array might look something like this</p>

_If no client by the provided id is present a new client will be created_

<p>Update an existing Learning Locker Client by $id and $data</p>
`LearningLocker::client($id)->update($data);`