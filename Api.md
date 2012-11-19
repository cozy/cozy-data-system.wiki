### API data

This api is used to manage data directly with 4 common operations : create, read, update and delete and utiliy functions like exist, find or merge.

All data are written with JSON (request and response). 200 code is default success response. 404 is returned when corresponding document is not found and 500 is returned when server error occured. 

    GET /data/exist/:id/    Answer: {exist: true/false}. 
    GET /data/:id/          Get document equal to ID.
    POST /data/             Create a document and generate a new ID for it. 
                            Doc is sent as reponse  {_id:<generated id>,...} with 201 as response code.
    POST /data/:id/         Create document and assign it given ID.
    PUT  /data/:id/ 	    Update document :id. Old version is fully overwrittend by the new one.
    PUT  /data/upsert/:id/  Update or create, generate id automatically. 
                            201 response code is send in case of creation.
    DELETE /data/:id/       Delete document: id. 204 is returned when success occurs.
    PUT /data/merge/:id/    Update document: id only for given fields.

### API request

Request API is used to retrieve documents depending on their properties through CouchDB views.

    POST /request/:type/:req_name/      Return requests result. 
                                        Return a table key/value given by corresponding CouchDB view.
                                        Params:
                                           key: returns only documents for this key
                                           limit: number of documents returned
                                           skip: number of documents to skip
                                           startkey: returns only documents since this key
                                           endkey: returns only documents until this key

    PUT /request/type/:req_name/          Create or update view corresponding to request name.
                                          Params:
                                             map: map function
                                             reduce: reduce function (optional)
    PUT /request/:type/:req_name/destroy  Delete all docs that should be returned by this request. 
                                          Accept same params as POST /request/:req_name
    DELETE /request/:req_name/            Delete view :req_name. Return 204 if it succeeds


### API data/attachments

    POST /data/:id/attachments/           Expect a file send through a multipart form.
                                          Save this file as attachment of document :id
                                          Form params:
                                              name: Force the file name.
    GET /data/:id/attachments/:name       Download file :name attached to document :id
    DELETE /data/:id/attachments/:name    Remove file :name attached to document :id


### API data/index

    POST /data/index/:id           Index given field for document :id
                                   Params:
                                        fields: An array of text fields that must be indexed.
    POST /data/search/:type        Send the 10 documents that match the best given query
                                   Params:
                                        query: string search query
    DELETE /data/index/:id         Remove indexation for document :id
    DELETE /data/index/clear-all/  Clear all indexes