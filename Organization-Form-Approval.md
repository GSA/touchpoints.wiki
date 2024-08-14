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