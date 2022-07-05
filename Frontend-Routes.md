## Auth:

`/login` - Lets a user sign into their account to view their data.
`/signup` - lets a user sign up for an account to start using the app.

## Notes:

`/` - The root delivers a users default notebook with their notes inside of it. Or links to signup and login if there is no session.
`/notebooks/:notebookId` - Renders the notes inside of a notebook by it's id.

## Notebooks:

`/notebooks` - Renders the notebooks a user has.
`/notebooks/:notebookId` - Renders all of the notes contained in a specific notebook.