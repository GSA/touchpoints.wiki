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

##### Organization Manager - User who manages an Organization and its Forms

* Manage an Organization
* Manage Users for an Organization
* Manage Forms for an Organization
* Assigns Form Managers and Response Viewers to Forms

##### Form Manager - User who manages one or more Forms

* Manage an Organization's Forms and Responses.

##### Response Viewer

* Read-only access to a Form and its Responses

##### Public users

* a non logged-in public user who uses a .gov website to access and or complete a Touchpoint form

---

### Assumptions

* Users can only belong to 1 Organization at a time
* A User can only be added to a Form that belongs to the same Organization as the User

### How do Personas map to Roles & [Permissions](PERMISSIONS.md)?

* Admin has `admin` flag set
* Organization Manager has `organization_manager` flag set, and permissions apply for the Organization the user belongs to
* Form Manager & Response Viewer can login and do not have `admin` flag set
* Form Manager can login and has `FormManager` relation in a `UserRole` record
* Response Viewer can login and has `ResponseViewer` relation in a `UserRole` record
* Public users do not login

---

For more detailed information on how each Persona can use Touchpoints, see
the [Use Cases](USE_CASES.md).
