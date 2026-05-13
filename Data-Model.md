⏪ [Product Cycle](./Software-Development-Process.md#the-product-cycle)

---

Below is a visual representation of [`db/schema.rb`](https://github.com/GSA/touchpoints/blob/main/db/schema.rb).

![](./assets/erd.png)

The diagram was generated with [rails-erd](https://github.com/voormedia/rails-erd)

##### How can I update this diagram?

After making any changes to `db/schema.rb`,
run `erd` to create `erd.pdf`. Convert that erd.pdf to .png (using OSX Preview).
Then update /assets/erd.png ✅

##### How can I install rails-erd?

rails-erd requires Graphviz. On Mac OSX, Install graphviz using `brew install graphviz`.
Run `gem install rails-erd` to install rails-erd.

---

### Object state diagrams

##### Form

![](./assets/object-state-diagrams/Form-default.png)

##### Submission

![](./assets/object-state-diagrams/Submission-default.png)

---

##### Service

![](./assets/object-state-diagrams/Service-default.png)

##### Collection

![](./assets/object-state-diagrams/Collection-default.png)

---

##### Website

![](./assets/object-state-diagrams/Website-production_status.png)

##### Digital Product

![](./assets/object-state-diagrams/DigitalProduct-default.png)

##### Digital Service Account

![](./assets/object-state-diagrams/DigitalServiceAccount-default.png)

![](./assets/object-state-diagrams/)



---

### Collections schema

See file definition for

* Service Providers
* Services
* Collections
* OMB CX Reporting Collections

at https://github.com/GSA/touchpoints/tree/develop/docs/models