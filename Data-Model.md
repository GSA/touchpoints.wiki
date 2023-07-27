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


---

### OMB CX Reporting Collections


|Field   Name | Sample Input | Format | Description|
|-- | -- | -- | --|
|id | 190 | Number | Unique   number for each set of survey responses. Each number indicates a unique   survey deployed by the HISPs. Each row corresponds to a unique survey.|
|collection_id | 57 | Number | Unique   number for a collection record. A collection record is generated for each   HISP each reporting quarter. A collection record may include multiple surveys   for the HISP service for the quarter.|
|collection_year | 2021 | Year | Year   of data collection|
|collection_quarter | 1 | Quarter | Quarter   of data collection|
|collection_name | CX   Quarterly Reporting | Text | Name   of collection; same for all HISPs|
|collection_organization_id | 2139 | Number | Unique   number for each department. A department may contain several HISPs.|
|collection_organization_name | DHS | Text | Name   of department|
|collection_organization_abbreviation | Department   of Homeland Security | Text | Abbreviation   of each department name|
|service_provider_id | 7 | Number | Unique   number for each HISP|
|service_provider_name | Customs   and Border Protection | Text | Name   of HISP|
|service_provider_organization_id | 2139 | Number | Unique   number for each department. A department may contain several HISPs.|
|service_provider_organization_name | Department   of Homeland Security | Text | Name   of department|
|service_provider_organization_abbreviation | DHS | Text | Abbreviation   of each department name|
|service_provided | Travelers   who contact the TCC about four travel programs (EVUS, ESTA, ADIS, and TTP) by   phone or email | Text | Free   text, HISP provides a description of the designated service provided at the   point of the reported survey.|
|service_id | 10 | Number | Unique   number of the designated service associated with the reported survey.|
|service_name | Contacting   the CBP contact center | Text | Name   of designated service associated with the reported survey|
|transaction_point |   | Text | Free   text, HISP provides a description of the transaction point where the reported   survey is provided to the customers.|
|channel |   | Text | Mode   by which the reported survey is deployed.|
|volume_of_customers | 0 | Number | Total   number of customers served by the HISP within the designated service for the   quarter|
|volume_of_customers_provided_survey_opportunity | 0 | Number | Total   number of customers provided with the reported customer feedback survey for   the designated service during the quarter|
|volume_of_respondents | 0 | Number | Total   number of survey responses for the quarter|
|omb_control_number | OMB   Control Number | Text | HISP   provides the OMB Control Number associated with the reported survey|
|federal_register_url | Federal   Register URL | Text | HISP   provides the Federal Register URL associated with the reported survey|
|q1_text |   | Text | Text   of the question measuring satisfaction in the reported survey|
|q1_1 | 0 | Number | Total   number of responses for 1-strongly disagree on a 1-5 bi-directional Likert Scale.|
|q1_2 | 0 | Number | Total   number of responses for 2-disagree on a 1-5 bi-directional Likert Scale.|
|q1_3 | 0 | Number | Total   number of responses for 3-neutral on a 1-5 bi-directional Likert Scale.|
|q1_4 | 0 | Number | Total   number of responses for 4-agree on a 1-5 bi-directional Likert Scale.|
|q1_5 | 0 | Number | Total   number of responses for 5-strongly agree on a 1-5 bi-directional Likert Scale.|
|q2_text |   | Text | Text   of the question measuring trust in the reported survey|
|q2_1 | 0 | Number | Total   number of responses for 1-strongly disagree on a 1-5 bi-directional Likert Scale.|
|q2_2 | 0 | Number | Total   number of responses for 2-disagree on a 1-5 bi-directional Likert Scale.|
|q2_3 | 0 | Number | Total   number of responses for 3-neutral on a 1-5 bi-directional Likert Scale.|
|q2_4 | 0 | Number | Total   number of responses for 4-agree on a 1-5 bi-directional Likert Scale.|
|q2_5 | 0 | Number | Total   number of responses for 5-strongly agree on a 1-5 bi-directional Likert Scale.|
|q3_text |   | Text | Text   of the question measuring effectiveness in the reported survey|
|q3_1 | 0 | Number | Total   number of responses for 1-strongly disagree on a 1-5 bi-directional Likert Scale.|
|q3_2 | 0 | Number | Total   number of responses for 2-disagree on a 1-5 bi-directional Likert Scale.|
|q3_3 | 0 | Number | Total   number of responses for 3-neutral on a 1-5 bi-directional Likert Scale.|
|q3_4 | 0 | Number | Total   number of responses for 4-agree on a 1-5 bi-directional Likert Scale.|
|q3_5 | 0 | Number | Total   number of responses for 5-strongly agree on a 1-5 bi-directional Likert Scale.|
|q4_text |   | Text | Text   of the question measuring ease in the reported survey|
|q4_1 | 0 | Number | Total   number of responses for 1-strongly disagree on a 1-5 bi-directional Likert Scale.|
|q4_2 | 0 | Number | Total   number of responses for 2-disagree on a 1-5 bi-directional Likert Scale.|
|q4_3 | 0 | Number | Total   number of responses for 3-neutral on a 1-5 bi-directional Likert Scale.|
|q4_4 | 0 | Number | Total   number of responses for 4-agree on a 1-5 bi-directional Likert Scale.|
|q4_5 | 0 | Number | Total   number of responses for 5-strongly agree on a 1-5 bi-directional Likert Scale.|
|q5_text |   | Text | Text   of the question measuring efficiency in the reported survey|
|q5_1 | 0 | Number | Total   number of responses for 1-strongly disagree on a 1-5 bi-directional Likert Scale.|
|q5_2 | 0 | Number | Total   number of responses for 2-disagree on a 1-5 bi-directional Likert Scale.|
|q5_3 | 0 | Number | Total   number of responses for 3-neutral on a 1-5 bi-directional Likert Scale.|
|q5_4 | 0 | Number | Total   number of responses for 4-agree on a 1-5 bi-directional Likert Scale.|
|q5_5 | 0 | Number | Total   number of responses for 5-strongly agree on a 1-5 bi-directional Likert Scale.|
|q6_text |   | Text | Text   of the question measuring transparency in the reported survey|
|q6_1 | 0 | Number | Total   number of responses for 1-strongly disagree on a 1-5 bi-directional Likert Scale.|
|q6_2 | 0 | Number | Total   number of responses for 2-disagree on a 1-5 bi-directional Likert Scale.|
|q6_3 | 0 | Number | Total   number of responses for 3-neutral on a 1-5 bi-directional Likert Scale.|
|q6_4 | 0 | Number | Total   number of responses for 4-agree on a 1-5 bi-directional Likert Scale.|
|q6_5 | 0 | Number | Total   number of responses for 5-strongly agree on a 1-5 bi-directional Likert Scale.|
|q7_text |   | Text | Text   of the question measuring employee interaction in the reported survey|
|q7_1 | 0 | Number | Total   number of responses for 1-strongly disagree on a 1-5 bi-directional Likert Scale.|
|q7_2 | 0 | Number | Total   number of responses for 2-disagree on a 1-5 bi-directional Likert Scale.|
|q7_3 | 0 | Number | Total   number of responses for 3-neutral on a 1-5 bi-directional Likert Scale.|
|q7_4 | 0 | Number | Total   number of responses for 4-agree on a 1-5 bi-directional Likert Scale.|
|q7_5 | 0 | Number | Total   number of responses for 5-strongly agree on a 1-5 bi-directional Likert Scale.|
|q8_text |   | Text | HISP   may provide text of additional question of interest.|
|q8_1 | 0 | Number | Total   number of responses for 1-strongly disagree on a 1-5 bi-directional Likert Scale.|
|q8_2 | 0 | Number | Total   number of responses for 2-disagree on a 1-5 bi-directional Likert Scale.|
|q8_3 | 0 | Number | Total   number of responses for 3-neutral on a 1-5 bi-directional Likert Scale.|
|q8_4 | 0 | Number | Total   number of responses for 4-agree on a 1-5 bi-directional Likert Scale.|
|q8_5 | 0 | Number | Total   number of responses for 5-strongly agree on a 1-5 bi-directional Likert Scale.|
|q9_text |   | Text | HISP   may provide text of additional question of interest.|
|q9_1 | 0 | Number | Total   number of responses for 1-strongly disagree on a 1-5 bi-directional Likert Scale.|
|q9_2 | 0 | Number | Total   number of responses for 2-disagree on a 1-5 bi-directional Likert Scale.|
|q9_3 | 0 | Number | Total   number of responses for 3-neutral on a 1-5 bi-directional Likert Scale.|
|q9_4 | 0 | Number | Total   number of responses for 4-agree on a 1-5 bi-directional Likert Scale.|
|q9_5 | 0 | Number | Total   number of responses for 5-strongly agree on a 1-5 bi-directional Likert Scale.|
|q10_text |   | Text | HISP   may provide text of additional question of interest.|
|q10_1 | 0 | Number | Total   number of responses for 1-strongly disagree on a 1-5 bi-directional Likert Scale.|
|q10_2 | 0 | Number | Total   number of responses for 2-disagree on a 1-5 bi-directional Likert Scale.|
|q10_3 | 0 | Number | Total   number of responses for 3-neutral on a 1-5 bi-directional Likert Scale.|
|q10_4 | 0 | Number | Total   number of responses for 4-agree on a 1-5 bi-directional Likert Scale.|
|q10_5 | 0 | Number | Total   number of responses for 5-strongly agree on a 1-5 bi-directional Likert Scale.|
|q11_text |   | Text | HISP   may provide text of additional question of interest.|
|q11_1 | 0 | Number | Total   number of responses for 1-strongly disagree on a 1-5 bi-directional Likert Scale.|
|q11_2 | 0 | Number | Total   number of responses for 2-disagree on a 1-5 bi-directional Likert Scale.|
|q11_3 | 0 | Number | Total   number of responses for 3-neutral on a 1-5 bi-directional Likert Scale.|
|q11_4 | 0 | Number | Total   number of responses for 4-agree on a 1-5 bi-directional Likert Scale.|
|q11_5 | 0 | Number | Total   number of responses for 5-strongly agree on a 1-5 bi-directional Likert Scale.|
|created_at | 2021-07-02   21:46:03 UTC | Date | Date   of survey record creation by OMB|
|updated_at | 2021-08-04   19:29:49 UTC | Date | Date   of survey record update by HISP and/or modifcation and review by OMB|
|operational_metrics |   | Text | Free   text, HISP may provide any additional text describing operational metrics   associated with designated service of the reported survey.|


