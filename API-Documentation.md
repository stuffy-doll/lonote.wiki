# API Documentation

## Notebooks
`GET` - /notebooks/users/:userId
* User sees all their Notebooks displayed on the page

`POST` - /notebooks/users/:userId
* User can create a new Notebook right from the notebooks page

`DELETE` - /notebooks/:notebookId
* User can delete a Notebook they no longer wish to keep

## Notes
`GET` - /notes/users/:userId
* User sees the notes stored in a given notebook id page

`POST` - /notes/users/:userId
* User can post a new note from the give notebook id page

`PUT/PATCH` - /notes/:noteId
* User can edit the content of a note

`DELETE` - /notes/:noteId
* User can delete a note
