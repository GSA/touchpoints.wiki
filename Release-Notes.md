# Release Notes


Friday, June 7, 2019

* Service Manager can specify customizable Character Limit for a Touchpoint's Form
* Service Manager can specify 1) whitelist URL and 2) whitelist Test URL for a Touchpoint's Form
* Improve display of Submissions results table for wide body by truncating text to 80 characters, showing full text on mouseover, and allowing horizontal scrolling of the table.
* Touchpoints URL's now supports Submissions with ?location_code= parameters
* Admin-only-for-now can generating PRA Part A form to .docx
* A11 Submission is validated by requiring at least 1 of 7 questions to be answered
* Remove GTM from Touchpoints
  * Draft documentation on [how to use Touchpoints with GTM](https://github.com/GSA/touchpoints/wiki/Deploying-a-Touchpoint-via-GTM)
* Address ATO findings:
  * Add Noopener links to prevent tab-nabbing
  * Implement basic maintenance page