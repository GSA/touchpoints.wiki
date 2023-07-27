⏪ [Product Cycle](./Product-Cycle)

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


#### Collections schema


|Field Name | Sample Input | Format | Description |
|-- | -- | -- | -- |
| id | 66 | Number | Unique   number for a collection record. A collection record is generated for each   HISP each reporting quarter. A record indicates whether HISP has reported   survey(s) for the quarter, as well as how many surveys were reported. |
| name | CX   Quarterly Reporting | Text | Name   of collection; same for all HISPs |
| start_date | 10/1/20 | Date | Start   date of the reporting quarter |
| end_date | 12/31/20 | Date | End   date of the reporting quarter |
| service_provider_id | 36 | Number | Unique   number for each HISP |
| service_provider_name | Farm   Service Agency | Text | Name   of HISP |
| service_provider_organization_id | 2098 | Number | Unique   number for each department. A department may contain several HISPs. |
| service_provider_organization_name | Department   of Agriculture | Text | Name   of department |
| service_provider_organization_abbreviation | USDA | Text | Abbreviation   of each department name |
| organization_id | 2098 | Number | Unique   number for each department. A department may contain several HISPs. |
| organization_name | Department   of Agriculture | Text | Name   of department |
| organization_abbreviation | USDA | Text | Abbreviation   of each department name |
| user_email |   | Text | Email   of POC for each HISP |
| year | 2021 | Year | Year   of reported data |
| quarter | 1 | Quarter | Quarter   of reported data |
| reflection | This   FY21 first quarter report completes the data collection for the first annual   FPAC Producer Satisfaction Survey… | Text | Each   HISP provide a reflection text on the insights gleaned from all surveys for   the quarter. |
| created_at | 2021-07-06   20:25:51 UTC | Date | Timestamp   for creation of collection record |
| updated_at | 2021-08-04   16:29:20 UTC | Date | Timestamp   for update to the collection record. May reflection HISP POC updating records   and/or OMB reviewing data submission and approval to publish. |
| rating | PARTIAL | Text | OMB   provides a rating of the data submission after review. |
| aasm_state | draft | Text | Indicates   whether HISP records are in draft, submitted, or published. Draft is when OMB   creates the collection record. Submitted indicates that HISP has   affirmatively provided data submission. Published indicates that OMB has   reviewed and cleared data submission for publishing. OMB uses the published   tag as filter for HISPs that met the data reporting requirements. |
| integrity_hash |   | Text | This   is an auto-generated tag for unique record. |
| omb_cx_reporting_collections_count | 1 | Number | Number   of surveys submitted by the HISPs for the quarter. |

