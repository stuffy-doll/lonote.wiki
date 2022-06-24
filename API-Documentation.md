# API Documentation

## Notebooks
`GET` - /notebooks
* User sees all their Notebooks displayed on the page

`POST` - /notebooks
* User can create a new Notebook right from the notebooks page

`PUT/PATCH` - /notebooks/:notebookId
* User can update a Notebook's name/add notes to the Notebook

`DELETE` - /notebooks/:notebookId
* User can delete a Notebook they no longer wish to keep

## Notes
`GET` - /notebooks/:notebookId/notes
* User sees the notes stored in a given notebook id page

`POST` - /notebooks/:notebookId/notes
* User can post a new note from the give notebook id page

`PUT/PATCH` - /notes/:noteId
* User can edit the content of a note

`DELETE` - /notes/:noteId
* User can delete a note
