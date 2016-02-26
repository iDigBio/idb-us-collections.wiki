## Adding new collections to the list
New collections can be added using the following Google form:  
[New Collection Webform](https://docs.google.com/forms/d/1slWOvxuLpuPdvDihSibLQq9BPsOqPzK8Hh93zCW3dRI/viewform)

Please reference the form field help text and [collections metadata](https://github.com/iDigBio/idb-us-collections#metadata) for guidance in filling in the appropriate information. Also, it is important to leave a comment about your submission in the "Comments/Remarks about your edit" field as it helps add context to the request. 

## Edit existing collections

Editing existing collections can be done by visiting the [collections list](https://www.idigbio.org/portal/collections) on the iDigBio Portal where each collection will have a link to "Update/Add Information". Clicking the link takes you to a pre-populated version of the Google form with current information about the collection of interest. Once you have made your edits and added a comment about your edit, you can submit the form to iDigBio.    
  
## Processing new collections and edits

Each time the Google form is submitted, a corresponding issue ticket is submitted to this project: [https://github.com/iDigBio/idb-us-collections/issues](https://github.com/iDigBio/idb-us-collections/issues)    

The tickets include both the JSON needed to create/edit a collection file and remarks about the request. Tickets can be assigned to iDigBio staff members for data validation and/or follow up with the requester. Once an issue has been validated, it can be marked with the "approved" label. 

## Preparing a new release for the Portal
Every issue marked with the label "approved" should have a corresponding branch and pull request. These PR's will validate the collection file for JSON syntax, unique collection ID's, and metadata, using TravisCI, and can be merged once they have been confirmed as build passing. The correspond issue can then be marked as closed.

