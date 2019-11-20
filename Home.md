
<p align="center">
<a href="https://laravel.com/docs/"><img align="center" width="50px" height="56px" src="https://laravel.com/img/logomark.min.svg" alt="Laravel Documentation"></a>
&nbsp;&nbsp;&nbsp;
<a href="#"><img align="center" width="25px" height="25px" src="https://www.iconsdb.com/icons/preview/royal-blue/plus-7-xxl.png" alt="plus"></a>
&nbsp;&nbsp;&nbsp;
<a href="https://docs.learninglocker.net/"><img align="center" width="50px" height="56px" src="https://www.ht2labs.com/wp-content/uploads/2019/03/learning-locker-logo-icon.png" alt="Learning Locker Documentation"><a/>
</p>

<h1 align="center">Laralocker Wiki</h1>

<p align="center">A Laravel package for Learning Locker® the most installed Learning Record Store in the world.</p>


<h2>Table of Contents</h2>
<p><b>1. Setup Instructions</b></p>
  <p>1.1. Package Installation</p>
<p><b>2. Usage Instructions</b></p>
  <p>2.1. <a href="https://github.com/ijeffro/laralocker/wiki/Clients">Clients</a></p>
  <p>2.2. <a href="https://github.com/ijeffro/laralocker/wiki/Dashboards">Dashboards</a></p>
  <p>2.3. <a href="https://github.com/ijeffro/laralocker/wiki/Downloads">Downloads</a></p>
  <p>2.4. <a href="https://github.com/ijeffro/laralocker/wiki/Exports">Exports</a></p>
  <p>2.5. <a href="https://github.com/ijeffro/laralocker/wiki/Journey-Progress">Journey Progress</a></p>
  <p>2.6. <a href="https://github.com/ijeffro/laralocker/wiki/Journeys">Journeys</a></p>
  <p>2.7. <a href="https://github.com/ijeffro/laralocker/wiki/Organisations">Organisations</a></p>
  <p>2.8. <a href="https://github.com/ijeffro/laralocker/wiki/Persona-Attributes">Persona Attributes</a></p>
  <p>2.9. <a href="https://github.com/ijeffro/laralocker/wiki/Persona-Identifiers">Persona Identifiers</a></p>
  <p>2.9. <a href="https://github.com/ijeffro/laralocker/wiki/Personas">Persona</a></p>
  <p>2.10. <a href="https://github.com/ijeffro/laralocker/wiki/Queries">Queries</a></p>
  <p>2.11. <a href="https://github.com/ijeffro/laralocker/wiki/Roles">Roles</a></p>
  <p>2.12. <a href="https://github.com/ijeffro/laralocker/wiki/Statements">Statements</a></p>
  <p>2.13. <a href="https://github.com/ijeffro/laralocker/wiki/Stores">Stores</a></p>
  <p>2.14. <a href="https://github.com/ijeffro/laralocker/wiki/Users">Users</a></p>
  <p>2.15. <a href="https://github.com/ijeffro/laralocker/wiki/Visualisations">Visualisations</a></p>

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





<h3>Clients</h3>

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

