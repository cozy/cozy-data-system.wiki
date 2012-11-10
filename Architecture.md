## Concept

The Data System is a layer between Cozy apps and services required by them. The main purpose of this is to allow the management of app permissions and pub/sub features. 
The DS will also provide services like mail sending, pictures resizing...

The Data System commands are available through a REST [[API]].

## Schema

![Architecture Schema](http://blog.cozycloud.cc/assets/images/archi_data_system.png)

## Technos

* Written with [[Coffeescript|http://coffeescript.org/]] upon [[NodeJS|http://nodejs.org/]]
* [[Cradle|https://github.com/cloudhead/cradle]] is the client used to connect to Database.
* [[request-json|https://github.com/mycozycloud/request-json]] is the client used to connect to indexer.
* Database is [[CouchDB|http://couchdb.apache.org/]]
* Indexer is a small [[Tornado|http://www.tornadoweb.org/]] server that takes advantage of [[Whoosh|https://bitbucket.org/mchaput/whoosh/wiki/Home]] to index data.
* [[JugglingDB|https://github.com/1602/jugglingdb]] is used inside apps to connect to DS trough a specific adapter called [[jugglindb-cozy-adpater|https://github.com/mycozycloud/jugglingdb-cozy-adapter]]
