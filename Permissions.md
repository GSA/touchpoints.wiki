Users in Touchpoints have varying levels of permissions:

1. At the top level, there is the `Admin` role, which is limited to members of the Touchpoints team.
1. Still at the global level, there are some roles that grant a user permissions over all resources of a certain type. Resource types are, for instance, Forms, Services, Websites, etc.
1. Users and resources each belong to a single Organization. There are some roles that grant a user permissions over all resources of a certain type that belong to the user's Organization.
1. At the lowest level, users can have various roles per-resource (exp. Form Manager, Website Contact).

### How roles are granted
1. Global and per-organization roles can only be assigned by a Touchpoints `Admin`.
2. Per-resource roles can generally be granted by non-`Admin` users who have the necessary global, per-organization or per-resource roles. 

### Roles by resource type

#### Roles that span all resources

* `Admin` - global, access to all aspects of Touchpoints System

#### Roles related to Forms and their Responses

* `Form Manager` - per-resource, access to all aspects of a form and its responses
* `Response Viewer` - per-resource, read-only access to a form and its responses
* `Organizational Data Admin` - per-organization, has API access to all form responses for all forms that belong to the organization (eg: CDO/CTO/CIOs, for FOIA purposes)
* `Organizational Form Approver` - per-organization, responsible for approving all forms that belong to an organization

#### Roles related to the Digital Registry

* `Registry Manager` - global, can manage everything under [/admin/registry](https://touchpoints.app.cloud.gov/admin/registry)
* `Organizational Website Manager` - per-organization, can edit all Website records for an organization
* `Website Contact` - per-resource, can edit the record for a Website

#### Roles related to Services

* `Service Manager` - global, can manage everything under [/admin/service_providers](https://touchpoints.app.cloud.gov/admin/service_providers) and [/admin/services](https://touchpoints.app.cloud.gov/admin/services)
* `Service Contact` - per-resource, can edit the record for a Service

#### Roles related to Data Collections & Performance

* `Performance Manager` - global, can manage everything under [/admin/performance](https://touchpoints.app.cloud.gov/admin/performance)

### Organizational considerations for organizing CX and feedback

An organization may choose to have a single form for many websites or sections of sites, and add all the users to it.

This creates a high coordination-cost between the website(s) and Touchpoints form.

<img width="669" alt="each-user" src="https://github.com/user-attachments/assets/49977e8f-7b6e-43ee-877a-f5b48abb056d">

--

An organization may choose to have a multiple forms for many websites or sections of sites, and add all the users to each form.

This creates a less coordination-cost between the website(s) and Touchpoints form, and improves how feedback channels are aligned with users.

<img width="752" alt="each-form" src="https://github.com/user-attachments/assets/9c78a24a-876c-48d8-92d9-087b5b772728">

--

An organization may choose to have a single form for many websites or sections of sites, and add only specific CX users to the form's permissions, and handle the coordination of feedback to the website users outside of Touchpoints. This creates the lowest coordination-cost and establishes visibility and ownership of feedback, yet relies on human communication and action to be responsive to feedback.

This creates a less coordination-cost between the website(s) and Touchpoints form, and improves how feedback channels are aligned with users.

<img width="731" alt="admin-distribution" src="https://github.com/user-attachments/assets/5bf03153-dc2c-45e6-bb09-59f94dc2dc5b">



---
