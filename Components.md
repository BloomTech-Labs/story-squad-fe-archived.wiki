Story Squad's components are grouped in sections, indexed, then further subdivided into component folders which contain a single component and its test file. 

Listed below is each section, as well as a brief overview of the components it contains.

## admin-dashboard
components that control the admin's interactions with the app.

### accounts list
_**located at**: src/app/components/admin-dashboard/accounts/list_

Calls for a list of accounts and renders them in a table for admin account management.

### item 
_**located at**: src/app/components/admin-dashboard/cohort/list_

Fetches cohort data and renders it to a table row, with the option to delete or edit the cohort.

### list
_**located at**: src/app/components/admin-dashboard/cohort/list_

Takes in the above list items and renders them to a table. 

### edit
_**located at**: src/app/components/admin-dashboard/cohort/edit_

Takes in data from the selected table row, and allows the admin to update the applicable cohort info. 

### admin-navigation
_**located at**: src/app/components/admin-dashboard/navigation_

Material UI drawer containing navigational links specific to the admin dashboard.







