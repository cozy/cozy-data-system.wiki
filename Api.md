### API data

This api is used to manage data directly with 4 common operations : create, read, update and delete and utiliy functions like exist, find or merge.

-------------------------------------------------------------------------------------------
| GET  | /data/exist/:id/ Test if document :id is in the DB. Answer: {exist: true/false}. |
-------------------------------------------------------------------------------------------
GET 	/data/:id/ 	Récupère le document :id dans la base. Renvoie le document au format JSON si il existe, renvoie une erreur 404 sinon.
POST 	/data/ 	Crée un nouveau document et choisit l'id. Le document est envoyé dans le corps au format JSON. Renvoie {_id:<id généré>}.
POST	/data/:id/ 	Crée le document d'id :id. Le document est envoyé dans le corps au format JSON. Renvoie {_id: :id} en cas de succès, une erreur 409 sinon.
PUT 	/data/:id/ 	Met à jour le document d'id :id. L'ancienne version est écrasée par la nouvelle version. Renvoie le code 200 en cas de succès, 404 si le document n'existe pas.
PUT 	/data/upsert/:id/ 	Met à jour le document d'id :id si il existe, le crée sinon. Si le document existe déjà, le code 200 est renvoyé. Si il est créé, le code 201 est renvoyé avec {_id: :id}.
DELETE 	/data/:id/ 	Supprime le document d'id :id de la base. Renvoie le code 204 en cas de succès, 404 si le document n'existe pas.
PUT 	/data/merge/:id/ 	Ajoute ou modifie les champs dans body au format JSON au document d'id :id. Les autres champs ne sont pas modifiés. Renvoie le code 200 en cas de succès, 404 si le document n'existe pas.

### API request

L'API request est utilisée pour retrouver des documents en fonction de leurs propriétés. Elle se base sur les vues de CouchDB. Les méthodes et urls définies sont récpitulées dans le tableau.
GET 	/request/:req_name/ 	Permet d'accèder à la vue de nom :req_name de CouchDB. FIXME Ne permet pas d'ajoutre des options pour le moment. Renvoie un tableau contenant les associations clef/valeur de la vue. renvoie le code 404 si la vue n'existe pas.
PUT 	/request/:req_name/ 	Définir la vue de nom :req_name. Si la vue n'existe pas elle est créée, si elle existe elle est redéfinie. Une vue est composée d'une fonction map et d'une fonction reduce optionnelle. La définition d'une vue est contenu dans le corps de la requête au format JSON {map:<source de la fonction>,[reduce:<source de la fonction>]}.
DELETE 	/request/:req_name/ 	FIXME Supprime la vue de nom :req_name. Renvoie 204 en cas de succès, 404 si la vue n'existe pas. 

### API attachments

### API index