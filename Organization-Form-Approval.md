## Organizational Form Approval

* An Organization can request for Touchpoint's Admin to enable the "Organizational Form Approval" feature. 

* Enabling "Organizational Form Approval", adds an Approval workflow to Form publishing.

* The Organization is responsible for delegating the responsibility of approving forms.

* An Organizational Form Approver manages Forms that belong to an Organization by reviewing forms for approval to be published. 


---

## Visual comparison of the publishing workflow processes:

### Without Organizational Form Approval: Form Manager is responsible for all 3 steps

```mermaid

graph TD;

draft --> publish --> archive
```

### With Organizational Form Approval: Organizational Form Manager is responsible for the Approval step

```mermaid

graph TD;

draft --> submitForReview --> approve --> publish --> archive
OrganizationFormApprover --> |approves| --> approve

```

***

## Organization Form Approval Workflow

Enabling the feature `Organization Form Approval` modifies an organization's form publishing process in the following ways:

1. Form Manager creates and submits a form for organizational review.
![1](https://github.com/user-attachments/assets/2c0f1cf7-cb0a-45c8-94db-ef44dcbe7d33)
1. Organizational Form Approver is notified by email of the submission awaiting their review and may approve a form.
![2](https://github.com/user-attachments/assets/420d3f3d-03f7-481b-8121-5ae164e1914b)
1. If form is approved, the Form Manager is notified by email and will be able to publish the form.
![3](https://github.com/user-attachments/assets/7dffc8e4-e239-4b2a-a948-71e0b659f517)

---

## Touchpoints Admin 


* Only Touchpoints Admin can enable the Form Approval feature for an `Organization`

* On the `User` object, `Organizational Form Approver` role is enabled.

![Screenshot 2024-08-12 at 8 08 30 PM](https://github.com/user-attachments/assets/90ca912a-ecc2-4233-bb13-aa5f0647e13e)



