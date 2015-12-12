## Basic info:

**The rest interface is accessible at​:**
[_http://localhost:8080/pa165​/rest_](http://localhost:8080/pa165​/rest) (the number of the port may vary according to your Apache Tomcat settings), the REST interface is available for Song entity only. Please note that all commands are using/producing "Content-Type:application/json".

## Supported commands:

### GET

_http://localhost:8080/pa165​/rest/songs/{id}_ where {id} is the id of song you want to get,
example [http://localhost:8080/pa165​/rest/songs/1](http://localhost:8080/pa165​/rest/songs/1)

_http://localhost:8080/pa165​/rest/songs/{title}_ where {title} is the title of song you want to get,
example [http://localhost:8080/pa165​/rest/songs/Trashed](http://localhost:8080/pa165​/rest/songs/Trashed)

[http://localhost:8080/pa165​/rest/songs/list](http://localhost:8080/pa165​/rest/songs/list) which will list all stored songs

_http://localhost:8080/pa165​/rest/songs/{id}/listByAlbum_ where {id} is the id of album within which the songs will be listed,
example [http://localhost:8080/pa165​/rest/songs/1/listByAlbum](http://localhost:8080/pa165​/rest/songs/1/listByAlbum)

_http://localhost:8080/pa165​/rest/songs/{id}/{type}/listByAlbum_ where {id} is the id of album within which the songs will be listed and {type} can be either of value 'asc' - use ascending order, or 'dsc' - descending order,
example [http://localhost:8080/pa165​/rest/songs/1/asc/listByAlbum](http://localhost:8080/pa165​/rest/songs/1/asc/listByAlbum)

_http://localhost:8080/pa165​/rest/songs/{id}/listByMusician_ where {id} is the id of musician, from which the songs will be listed,
example [http://localhost:8080/pa165​/rest/songs/1/listByMusician](http://localhost:8080/pa165​/rest/songs/1/listByMusician)

_http://localhost:8080/pa165​/rest/songs/{id}/from={fromYear}to={toYear}/listByMusician_ where {id} is the id of musician, from which the songs will be listed, {fromYear} is the lower bound of the time span (songs released within this year are also included in the result) and {toYear} is the upper bound of the time span (songs released within this year are also included in the result),
example [http://localhost:8080/pa165​/rest/songs/1/from=1980to=1996/listByMusician](http://localhost:8080/pa165​/rest/songs/1/from=1980to=1996/listByMusician)

_http://localhost:8080/pa165​/rest/songs/{id}/listByGenre_ where {id} is the id of genre within which the songs will be listed,
example [http://localhost:8080/pa165​/rest/songs/1/listByGenre](http://localhost:8080/pa165​/rest/songs/1/listByGenre)


### CREATE

[http://localhost:8080/pa165​/rest/songs/create](http://localhost:8080/pa165​/rest/songs/create)

### DELETE

### PUT

