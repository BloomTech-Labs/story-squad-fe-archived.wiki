Story Squad's components are grouped in sections, indexed, then further subdivided into component folders which contain a single component and its test file. 

Listed below is each section, as well as a brief overview of the components it contains.

## admin-dashboard
Components that control the admin's interactions with the app

### accounts list (/list.component.tsx)
_**located at**: src/app/components/admin-dashboard/accounts/list_

* Calls for a list of accounts
* renders them in a table for admin account management.

### item (/item.component.tsx)
_**located at**: src/app/components/admin-dashboard/cohort/list_

* Fetches cohort data 
* Renders it to a table row, 
* Option to delete or edit the cohort.

### cohort list (/list.component.tsx)
_**located at**: src/app/components/admin-dashboard/cohort/list_

* Takes in cohort list items
* Renders them to a table. 

### edit cohort (/cohort.component.tsx)
_**located at**: src/app/components/admin-dashboard/cohort/edit_

* Takes in data from the selected table row
* Allows the admin to update the applicable cohort info. 

### admin-navigation (/admin-navigation.component.tsx)
_**located at**: src/app/components/admin-dashboard/navigation_

* Material UI drawer containing navigational links specific to the admin dashboard.

### create pdf (/create.component.tsx)
_**located at**: src/app/components/admin-dashboard/pdf/create_
* Takes in an uploaded PDF from the admin
* Converts it to a base64 string
* Sends it to the backend. 

### pdf list (/list.component.tsx)
_**located at**: src/app/components/admin-dashboard/pdf/list_

* Retrieves pdf info from the backend
* Creates a table so that the admin can select a pdf to view.

## admin-sign-in
Handles login functionality for site admins.

### admin sign-in (/sign-in.component.tsx)
_**located at**: src/app/components/admin-dashboard/pdf/list_

* Authenticates admin credentials and sets the token
* Routes to the admin dashboard. 

## child-dashboard
Components that control what a child user can see and do on the site.

### entry form (/form.component.tsx)
_**located at**: src/app/components/child-dashboard/creative-content-submission/form_

* Allows the child user to upload images of their submission as well as enter text
*  sends input to the backend to either create or update the corresponding weekly entry
* Allows the child to delete their entry

### activity list (/list.component.tsx)
_**located at**: src/app/components/child-dashboard/creative-content-submission/list_
* Creates a table for the current week's activities
* Links to the relevant prompt and the entry form

### current chapter (/current-chapter-link.component.tsx)
_**located at**: src/app/components/child-dashboard/current-chapter-link_

* Checks to see what week the child is on
* Links to a PDF display of that chapter

### child's progress (/kid-progress.component.tsx)
_**located at**: src/app/components/child-dashboard/kid-progress_

* Checks the child's progress on each of the current weekly tasks
* Returns appropriate links for the child
* Renders a dynamic progress bar

### Welcome Card (/welcome-card.component.tsx)
_**located at**: src/app/components/child-dashboard/welcome-card_
* Renders a welcome message for the logged-in child user.

## common
Components used in multiple places throughout the app, rather than in a specific section. 

### error handler (/error-handler.component.tsx)
_**located at**: src/app/components/common/error-handler_

* Detects errors
* When an error occurs, renders an alert with an appropriate message.

### materialize input (/materialize-input.component.tsx)
_**located at**: src/app/components/common/materialize-input_

* Takes in user input
* Returns that input styled via the site's theme

### private route (/private-route.component.tsx)
_**located at**: src/app/components/common/private-route_









































