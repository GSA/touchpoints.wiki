In Touchpoints,
an Organization can specify the "Organizational Form Approval" feature.

Enabling "Organizational Form Approval",
adds an Approval workflow to Form publishing.

The Organization is responsible for delegating the responsibility of approving forms.

On the `User` object, `Organizational Form Approver` role is enabled.
An Organizational Form Approver manages Forms that belong to an Organization. 


---

Here's a comparison of the publishing processes:

#### Without Organizational Form Approval

```mermaid

graph TD;

draft --> publish --> archive
```

#### With Organizational Form Approval

```mermaid

graph TD;

draft --> submitForReview --> approve --> publish --> archive

```

Enabling the feature `Organization Form Approval` modifies an organization's form publishing process in the following ways:

1. Form Manager submits a form for organizational review.
1. Organizational Form Approver reviews and may approve a form.
1. Form Manager publishes the form.

---

After creating and testing their form, the
Form Manager submits a form for organizational review.

![1](https://github.com/user-attachments/assets/2c0f1cf7-cb0a-45c8-94db-ef44dcbe7d33)

The Organizational Form Approver reviews and may approve the form.

![2](https://github.com/user-attachments/assets/420d3f3d-03f7-481b-8121-5ae164e1914b)

Form Manager can then publish the form.

![3](https://github.com/user-attachments/assets/7dffc8e4-e239-4b2a-a948-71e0b659f517)


---

### Touchpoints Admin can enable the Form Approval feature for an `Organization`

![Screenshot 2024-08-12 at 8 08 30 PM](https://github.com/user-attachments/assets/90ca912a-ecc2-4233-bb13-aa5f0647e13e)



