# API Endpoints - Mementos

### /api/1/mementos

##### GET
 * A GET request to this endpoint will retrieve all the mementos data associated with a user, including the created and received mementos for a user. This endpoint is called to load up all of the mementos metadata for a specific user in the mementos-list view.

##### POST
 * A POST request to this endpoint will save a new memento and add the user who created the memento as the author of the memento. We are also capturing and saving the Memento title, and the recipients associated with the memento in this request.

### /api/1/mementos/:id

##### PUT
 * A PUT request to this endpoint will add a moment to a memento, which creates a new moment in the database and updates the memento to which the moment has been added. This is called after the creation of a moment, when the user selects a memento to drop the moment into.

### /api/1/mementos/:id/:userType

##### GET
 * A GET request to this endpoint will retrieve all the data for a specific memento, including the memento title, all moments, and all of the moments' metadata.


