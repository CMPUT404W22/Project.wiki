## Update with the TA

## Progress:
* Kerry: completed everything regarding Author, did the API for author
* Celina: still working on the following, and is about the complete the database
* Junyao: worked on post, almost completed it today, did create and get post, and working on like and comments
* Have the react set up

## Questions:
* About author object: has id and url --> basically the same thing. For the author object, have an id field, and for url return the path + id
   * do we return just our authors or authors from everywhere else: when we ask for authors, it returns only your authors, but when we connect to other nodes. Whenever you make a request for list of authors, it gives authors available to your server and not other nodes. Some function that shows the list of nodes (for somewhere else?). It is a later part. 
   * for service, is it just service or is it something else? The path looks good to the TA
* if we are connected to 1 other nodes, and I want to grab all the authors, do I have to grab my authors and the other authors? Asking about using a path, then there is only one path to get it. Have to call that path on the other server. Other server gets path and feedback loop gets created.
    * whenever you get requests for list of authors, then return list that your server has. When connect to other nodes, connect to that API that returns the list of authors. There shouldnt be any feedback.
    * have a host ip address of server 2, call that api address, and add server id? (kind of missed this point)
    * call localhost/service/authors. Want from another server call api address/service/authors from their server. Shouldnt be any loop for asking for that particular server.
    * whenever you connect a node, have to call their specific server, and not the local host
    * what distinguished it is the api address
    * whenever you call your own /service/authors return your own list of authors, to get list of all the authors for another server, you have to call the own specific api
    * we have to create a different set of path for the api --> have set that connects to the backend, and different sets that connect to different api (not really) provide admin credentials to other groups so they can make api requests to the other end points that you already have. Everytime we get a new user and if they are on another node, then something. This is correct. 
* image post: connent type --> base 64 encoding, that is essentially encoding an image as ascii?
    * it is a big string
    * user will never upload binary? can just have a textfield. Convert image into base 64 and insert that string into your database. Do not handle binary blobs
* for the test case, for the backend we need test case. Do we need front end testcase? Like unit tests for the front end.
    * not really. Need test cases for API and models

## Expectations from the TA
* it is okay to use react for the front end
* want to see authentification done, post working properly like and comment post and delete and edit post, post images and url or the image itself, maybe can work on anything we want maybe working on inbox. Want to see posting and at least string working right. Want to see documentation
* he is okay with automated documentation--> swagger block, as long as there is documentation, he doesnt care how it looks, but cares what is in there. The default is fine.

Meeting from 5-7 on Wednesday