## Basic info:

**The rest interface is accessible at​:**
[_http://localhost:8080/pa165​/rest_](http://localhost:8080/pa165​/rest) (the number of the port may vary according to your Apache Tomcat settings), the REST interface is available for Song entity only.

## Supported commands:

### GET
please note that all GET commands are producing "Content-Type:application/json"

_http://localhost:8080/pa165​/rest/songs/{id}_ where {id} is the id of song you want to get,
example [http://localhost:8080/pa165​/rest/songs/1](http://localhost:8080/pa165​/rest/songs/1)

{title}
_http://localhost:8080/pa165​/rest/songs/{title}_ where {title} is the title of song you want to get,
example [http://localhost:8080/pa165​/rest/songs/Trashed](http://localhost:8080/pa165​/rest/songs/Trashed)



