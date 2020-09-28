# Backend Routes

## Session

* POST api/session
  * Logs in a user
* DELETE api/session
  * Logs out user

## Users

* GET api/users/{id}
  * Returns a user and their notes based on id
* POST api/users
  * Signs up a new user

## Notes

* POST api/notes
  * Creates a new note
* DELETE api/notes/{id}
  * Deletes a particular note based on an id

## Notebooks

* GET api/notebooks
  * Returns all of the notebooks associated with a particular user
* GET api/notebooks/{id}
  * Returns a particular notebook based on id
* POST api/notebooks
  * Creates a new notebook
* DELETE api/notebooks/{id}
  * Deletes a notebook based on id