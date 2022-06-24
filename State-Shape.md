Proposed State Shape For LoNote


```js
store = {
    session: {},
    notebooks: {
        // note that evernote allows you to create notes without manually putting it in a notebook. Setup a default notebook for this. 
        notebookId: {
            ...notebookData,
            notes: {...normalizedNotes}
            tasks: {...normalizedTasks} // Tasks is a feature I will work on after my two full CRUDS are done
        },
        optionalOrderedList: []
    }
}