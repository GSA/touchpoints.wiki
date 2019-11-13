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

##### Organization Manager - User who manages an Organization, and its Services and Touchpoints

* Manage Services and Touchpoints for an Organization
* Assigns Service Managers and Submissions Viewers to Services

##### Service Manager - User who manages one or more Services and Touchpoints

* Manage an Organization's Services, Touchpoints, Submissions.

Roles include: 1) .gov Webmaster

##### Submission Viewer

* Read-only access to a Service and its Touchpoints, Submissions

##### Public users

* a non logged-in public user who uses a .gov website to access and or complete a Touchpoint for a Service

---

### Assumptions

* Users can only belong to 1 Organization at a time
* A User can only be added to a Service that belongs to the same Organization as the User

### How do Personas map to Roles & [Permissions](PERMISSIONS.md)?

* Admin has `admin` flag set
* Organization Manager has `organization_manager` flag set, and permissions apply for the Organization the user belongs to
* Webmaster & Service Manager & Submission Viewer can login and do not have `admin` flag set
* Service Manager can login and has `ServiceManager` relation in a `UserService` record
* Submission Viewer can login and has `SubmissionViewer` relation in a `UserService` record
* Public users do not login

---

For more detailed information on how each Persona can use Touchpoints, see
the [Use Cases](USE_CASES.md).
