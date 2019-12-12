Who is Touchpoints built for?

A Persona represents a general category of user,
based on the user's behaviors and needs.
Often, Personas are "brought-to-life" via real-world examples, pictures, interviews.
Generally, Personas are a place to collect and display information related to user needs and how they interact with a system.

---

### List of Personas

##### System Administrator

* Manage all aspects of Touchpoints.
* Manage Organizations
* Manage Form Templates
* Inactivate Users

##### Organization Manager - User who manages an Organization and its Touchpoints

* Manage an Organization
* Manage Touchpoints for an Organization
* Assigns Touchpoints Managers and Submissions Viewers to Touchpoints

##### Touchpoint Manager - User who manages one or more Touchpoints

* Manage an Organization's Touchpoints and Submissions.

Roles include: 1) .gov Webmaster

##### Submission Viewer

* Read-only access to a Touchpoints and its Submissions

##### Public users

* a non logged-in public user who uses a .gov website to access and or complete a Touchpoint

---

### Assumptions

* Users can only belong to 1 Organization at a time
* A User can only be added to a Touchpoint that belongs to the same Organization as the User

### How do Personas map to Roles & [Permissions](PERMISSIONS.md)?

* Admin has `admin` flag set
* Organization Manager has `organization_manager` flag set, and permissions apply for the Organization the user belongs to
* Webmaster & Touchpoint Manager & Submission Viewer can login and do not have `admin` flag set
* Touchpoint Manager can login and has `TouchpointManager` relation in a `UserRole` record
* Submission Viewer can login and has `SubmissionViewer` relation in a `UserRole` record
* Public users do not login

---

For more detailed information on how each Persona can use Touchpoints, see
the [Use Cases](USE_CASES.md).
