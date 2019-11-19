
<p align="center">
<a href="https://laravel.com/docs/"><img align="center" width="50px" height="56px" src="https://laravel.com/img/logomark.min.svg" alt="Laravel Documentation"></a>
&nbsp;&nbsp;&nbsp;
<a href="#"><img align="center" width="25px" height="25px" src="https://www.iconsdb.com/icons/preview/royal-blue/plus-7-xxl.png" alt="plus"></a>
&nbsp;&nbsp;&nbsp;
<a href="https://docs.learninglocker.net/"><img align="center" width="50px" height="56px" src="https://www.ht2labs.com/wp-content/uploads/2019/03/learning-locker-logo-icon.png" alt="Learning Locker Documentation"><a/>
</p>

<h1 align="center">Laralocker Wiki</h1>

<p align="center">A Laravel package for Learning Locker® the most installed Learning Record Store in the world.</p>


<h2>Package Installation</h2>

<p><a href="https://laravel.com/docs/4.2">Laravel 4.2</a> requires <a href="https://github.com/ijeffro/laralocker/tree/1.0">Laralocker 1.0</a></p>
<p><a href="https://laravel.com/docs/5.0">Laravel 5+</a> requires <a href="https://github.com/ijeffro/laralocker/">Laralocker v2.0</a></p>

```bash 
composer require ijeffro/laralocker
```

<h2>Package Usage</h2>
<p>Use the Learning Locker Facade to access the (LRS) Learning Locker®</p>

``` php
use LearningLocker;
```

<h2>Learning Locker®</h2>

<p>The table below describes the routes that the HTTP interface provides. This interface is available for all models in Learning Locker®.The table below lists the models supported by REST HTTP interface.</p>

<p>To access this interface, you must additionally supply your Basic Auth details with each request in the Authorization header. Your Basic Auth details can be found under Settings > Clients.</p>
     

| Name	                     | API Model Name           | Description                                    |
|----------------------------|--------------------------|------------------------------------------------|
|  <a href="#client">Client</a>                     | `client`                 | Credentials that access HTTP Interfaces.       |
| Dashboard                  | `dashboard`              | Customisable grid of visualisations.           |
| Download                   | `download`               | Record of downloaded exports.                  |
| Export                     | `export`                 | Template for exporting statements.             |
| Journey                    | `journey`                | Journeys visualisation.                        |
| Journey Progress           | `journeyprogress`        | Journey progress.                              |
| Organisation               | `organisation`           | Container of clients, users and stores.        |
| Persona                    | `persona`                | Person with many identifiers and attributes.   |
| Persona Identifier         | `personaidentifier`      | Unique xAPI identifier for a persona.          |
| Persona Attribute          | `personaattribute`       | Attribute of a persona.                        |
| Query                      | `query`                  | Saved filter for statements.                   |
| Role                       | `role`                   | User permissions for accessing data.           |
| Store - (LRS)              | `store`                  | Container for xAPI data.                       |
| User                       | `user`                   | Login details for accessing the UI.            |
| Visualisation              | `visualisation`          | Graphical view of statements.                  |





<div id="client">
  <h2>Section 1</h2>
  <p>Click on the link to see the "smooth" scrolling effect.</p>
  <a href="#section2">Click Me to Smooth Scroll to Section 2 Below</a>
  <p>Note: Remove the scroll-behavior property to remove smooth scrolling.</p>
</div>

<div class="main" id="section2">
  <h2>Section 2</h2>
  <a href="#section1">Click Me to Smooth Scroll to Section 1 Above</a>
</div>





<h3>Clients</h3>

<p>It is accessible through the following REST HTTP interface: `http://www.example.org/api/v2/client`.</p>

<p>Clients allow you to access Learning Locker® via the REST HTTP interface. The model contains details for permissions, authenticating and storing the xapi request. An organisations is identified by the client's key and secret. You can request the clients with the following example.</p>

<a href="https://docs.learninglocker.net/http-clients/" target="blank"><p>Learning Locker® Client Documentation</p></a>


<h4>Code Example</h4>
<p>Get all the Learning Locker® clients from a particular organisation.</p>

```php 
LearningLocker::clients()->get();
```

<p>Get a single Learning Locker® client by the client id</p>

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

<h3>Dashboards</h3>
<h3>Downloads</h3>
<h3>Exports</h3>
<h3>Journeys</h3>
<h3>Journeys Progress</h3>
<h3>Organisations</h3>
<h3>Personas</h3>
<h3>Persona Identifier</h3>
<h3>Persona Attributes</h3>
<h3>Persona Imports</h3>
<h3>Queries</h3>
<h3>Roles</h3>
<h3>Statements</h3>
<h3>Statement Forwarding</h3>
<h3>Stores</h3>
<h3>Users</h3>
<h3>Visualisations</h3>

