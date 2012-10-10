### API data

This api is used to manage data directly with 4 common operations : create, read, update and delete and utiliy functions like exist, find or merge.

All data are written with JSON (request and response). 200 code is default success response. 404 is returned when corresponding document is not found and 500 is returned when server error occured. 

-------------------------------------------------------------------------------------------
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

L'API request est utilisée pour retrouver des documents en fonction de leurs propriétés. Elle se base sur les vues de CouchDB. Les méthodes et urls définies sont récpitulées dans le tableau.
GET 	/request/:req_name/ 	Permet d'accèder à la vue de nom :req_name de CouchDB. FIXME Ne permet pas d'ajoutre des options pour le moment. Renvoie un tableau contenant les associations clef/valeur de la vue. renvoie le code 404 si la vue n'existe pas.
PUT 	/request/:req_name/ 	Définir la vue de nom :req_name. Si la vue n'existe pas elle est créée, si elle existe elle est redéfinie. Une vue est composée d'une fonction map et d'une fonction reduce optionnelle. La définition d'une vue est contenu dans le corps de la requête au format JSON {map:<source de la fonction>,[reduce:<source de la fonction>]}.
DELETE 	/request/:req_name/ 	FIXME Supprime la vue de nom :req_name. Renvoie 204 en cas de succès, 404 si la vue n'existe pas. 

### API attachments

### API index