Story Squad's components are grouped in sections, indexed, then further subdivided into component folders which contain a single component and its test file. 

Listed below is each section, as well as a brief overview of the components it contains.

## admin-dashboard
components that control the admin's interactions with the app.

### accounts list
_located at: src/app/components/admin-dashboard/accounts/list_
Calls for a list of accounts and renders them in a table for admin account management.

### cohort list item 
_located at: src/app/components/admin-dashboard/cohort/list_
Fetches cohort data and renders it to a table row, with the option to delete or edit the cohort.

### cohort list
_located at: src/app/components/admin-dashboard/cohort/list_
Takes in the above list items and renders them to a table. 



### child-dashboard : 

The Child Dashboard is the heart of Story Squad; it serves as a hub for all of a child user's interactions with the site. 

Currently, the child-dashboard components are as follows:

#### current-chapter-link
Determines which part of the story the child is in and provides access to the relevant materials.

#### kid-progress
Relays the child's progress in a visual way; directs the child user's next interactions.

#### welcome-card
A visual component that makes up the rest of the UI for this area of the site.

### common
##### This component has a private route folder which redirects to home, if not signed in.It's found in the folder structure here: src/app/components/common

### dashboard
##### This component has folder to help create Parent Dashboard. The information of the kids, their progess  and participation levels are visible there.It also connects to payment page for subscription.It's found in the folder structure here: src/app/components/dashboard

### example
##### This component is only for development branch and starting point for new components.It's found in the folder structure here: src/app/components/example

### onboarding
##### This component has folders for sign in and sign up pages which are present on the home page.It's found in the folder structure here: src/app/components/onboarding

### pdf-display
##### This component links to the pdf of the current week.It's found in the folder structure here: src/app/components/pdf-display

### policies
##### This component has folders for Terms of service and Privacy Policy.It's found in the folder structure here: src/app/components/policies