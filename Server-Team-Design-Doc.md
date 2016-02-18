## First:
There should be no way to create accounts from the login page.  The admins should be the only users capable of creating accounts for students and faculty.  This makes the site more secure in general so random people accessing the site can't create accounts.  Students and faculty will just need to remember their username and password, and if we forget we can just ask Steve.

## Second:
The rest of the web service will be separate from the login screen, with a very different UI that will allow for switching asynchronously (without refresh) between the different list views.  The different list views will be "Internships", "Organizations", and the third list view will be different depending on the type of user:

### For Student users: 
the back-end will know that it's a student logged in, and give them a third list view of faculty with contact information

###For Faculty users: 
the back-end will know that it's a faculty member logged in, and give them a third list view of students with contact information

### For Admin users: 
the back-end will know that it's an admin logged in, and give them a third list view of students with contact information, and a fourth list view of faculty with contact information.  all of the elements of the different list views will have an "edit" option for the admin.  At the bottom of each list view, there will be an "add new item" button that the admin can click, that will bring up a small UI asking for input for that item.  For example, at the bottom of the "Organizations" list view, the admin can select "add new item", input Microsoft, 100 Billion/year, 280,00 employees, <description>, etc and click "Submit" in the popup UI.  If this flow of adding new items is the same for students, faculty, organizations, and internships, the system will be easy to implement and Steve will have a really easy time adding everything he wants.

## Third:
Every list view, for every user, will have a plain text search that filters items in the list based on whether or not they contain the exact text typed into the search box.  This requirement eliminates ambiguity for how to implement the search functionality, and gives everyone the search functionality that they probably desire, for filtering out items in the list they don't want to see.

## Fourth:
Every user will have a small editable profile page, that will be separate from the "different list views" page.
