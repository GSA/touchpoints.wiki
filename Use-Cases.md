How [Personas](./Personas) use the system, Touchpoints.
See [Permissions](./Permissions) for more information.

Government staff and representatives with .gov or .mil accounts
can sign up for a Touchpoints account and login. Touchpoints accounts
are not available for public Users.

### General User with Account

* A .gov or .mil employee for an Organization existing in Touchpoints can create an Account
* User with a Touchpoints Account can login

### System Administrator

* System Administrator can manage (CRUD) Organizations
* System Administrator can manage Users
* System Administrator can manage Services
* System Administrator can manage Touchpoints
* System Administrator can manage Form Templates
* System Administrator can perform all the functions of a Webmaster, Touchpoints Manager, and Submission Viewer

### Organization Manager `organization_manager`

* Organization Manager can manage an Organization
* Organization Manager can create a Touchpoint
* Organization Manager can add another User from the same Organization to a Touchpoint

### Webmaster `service_manager`

* Webmaster can get a .js Embed Code snippet
* Webmaster can add embed code to their website
* [outside Touchpoints] Webmaster can verify the Embed Code is working
* Webmaster to deploy website with Touchpoints embed code

### Touchpoint Manager `service_manager`

* Touchpoint Manager can edit an existing Touchpoint
* Touchpoint Manager can add another User from the same Organization as a Touchpoint Manager to a Touchpoint
* Touchpoint Manager can add another User from the same Organization as a Submission Viewer to a Touchpoint
* Touchpoint Manager can remove other Touchpoint Managers and Submissions Viewers from a Touchpoint

* Touchpoint Manager can see a Submission
* Touchpoint Manager is notified via email when a Submission is created
* [outside Touchpoints] Touchpoint Manager to deploy Touchpoints URL via tool of choice

### Submission Viewer `submission_viewer`

* Submission Viewer can view list of Services they have permission to

Within the scope a Service:

* Submission Viewer receives access by being added
* Submission Viewer can view a Touchpoint and its Submissions
* Submission Viewer can see a Submission

---

## For Public Users

### Public user

A Public user does not login.

* Public User visits a public Touchpoints URL
* Public User experiences a Touchpoint delivered to an external website, via javascript
  * Public User clicks a tab to see a Touchpoint
    * or Public User clicks a button to see a Touchpoint
    * or Public User *somehow triggers* an event to see a Touchpoint
* Public User creates a Response via a Touchpoint Form
