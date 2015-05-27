# Updating users

The user profile and permissions can be updated through the tenant administration UI. To do so, log in to the tenant UI as a tenant administrator and head to the user configuration. Use the search box to select the user you wish to update. Note that there are two distinct sections that can be updated: user properties and user permissions.

![Updating a user](https://raw.githubusercontent.com/wiki/CUL-DigitalServices/grasshopper-ui/img/update-user.png)

## User properties
The user properties exist of the user's name, username (email) and admin status. Changes to any of these can be persisted by clicking the 'Update user' button. Ticking the 'Admin' box promotes the user to an application administrator and grants the user edit access to all parts. If the user is only granted rights to a limited set of parts, untick the box and edit the user permissions instead.

## User permissions
The user permissions exist of a list of parts the user has edit access to. Tick/untick the parts the user should(n't) have edit access to and save the form with the 'Update user permissions' button at the bottom of the list. It's important to note that changes to the user permissions will not have any effect if the 'Admin' user property is ticked and the user is an application administrator.
