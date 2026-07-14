![image of Touchpoints logo](https://github.com/user-attachments/assets/321e530d-a0f3-4e36-83f2-cc15a37f3f7c)

 This wiki page will contain information on Touchpoint's lates updates and announcements. The information here will also be emailed to Touchpoint's users.

# 2024 - What's New?

* [Login.gov Integration Update](https://github.com/GSA/touchpoints/wiki/What%27s-New-in-Touchpoints%3F#logingov-integration-update)
* [Public Facing U.S Digital Registry Deprecated](https://github.com/GSA/touchpoints/wiki/What%27s-New-in-Touchpoints%3F#public-facing-us-digital-registry-deprecated)
* [Extended Account Deactivation Period](https://github.com/GSA/touchpoints/wiki/What's-New-in-Touchpoints%3F#extended-account-deactivation-period)
* [Improved Accessibility](https://github.com/GSA/touchpoints/wiki/What's-New-in-Touchpoints%3F#improved-accessibility)
* [Exporting Forms](https://github.com/GSA/touchpoints/wiki/What's-New-in-Touchpoints%3F#exporting-forms)
* [Tagging (spam) Responses](https://github.com/GSA/touchpoints/wiki/What's-New-in-Touchpoints%3F#tagging-spam-responses)


## Latest Updates
### Login.gov Integration Update

> [!IMPORTANT]
> **Login.gov User Attributes Update**

Dozens of users over the years have run into issues logging into Touchpoints when they also have a personal (non .gov/.mil) email address. Thus, Touchpoints has updated its integration with Login.gov. Now, the system selects your .gov/.mil email from all email addresses linked to your Login.gov account, rather than just the one from your most recent login. (The additional emails are not stored.) 

### Public Facing U.S Digital Registry Deprecated
> [!IMPORTANT]
> **U.S Digital Registry Deprecated As of September 19, 2024** 

As of September 19, 2024, [the public-facing Digital Registry search page](https://touchpoints.app.cloud.gov/registry) has been deprecated.

The U.S. Digital Registry originated in [OMB Memorandum M-17-06](https://www.whitehouse.gov/wp-content/uploads/legacy_drupal_files/omb/memoranda/2017/m-17-06.pdf). In September 2023, [M-23-22 ](https://www.whitehouse.gov/wp-content/uploads/2023/09/M-23-22-Delivering-a-Digital-First-Public-Experience.pdf)rescinded the requirement for GSA to maintain a digital registry of all websites and social media handles for agencies.

### Extended Account Deactivation Period

> [!IMPORTANT]
> **Extended Account Deactivation Period to 90 days:** 

Touchpoints users now have 90 days (up from 30 days) before their account is deactivated due to inactivity.  You  will receive a reminder email to login to prevent account deactivation 14 and 7 days prior to account deactivation. If your account becomes deactivated, just email us at [feedback-analytics@gsa.gov](mailto:feedback-analytics@gsa.gov) to have it reactivated.

### Improved Accessibility

> [!IMPORTANT]
> **Accessibility Enhancements:** 

We’ve updated the Touchpoints modal widget to enhance accessibility, especially for users navigating with a keyboard. The new modal is based on the standard USWDS modal component, replacing our previous custom-built version.

To further enhance accessibility, we’ve introduced AXE, a tool that automatically checks each page in the application for Section 508 compliance. This helps us to identify and fix accessibility issues earlier in the development process.

### Exporting Forms 

> [!NOTE] 
>#### Exporting forms with more than 1,000 responses: 

When you click the export csv button within the “Responses” tab, Touchpoints will initiate an asynchronous job. This process will take a few minutes, and you will receive an email with a link to download the export report. Please note the link will expire after 30 minutes of the initiation of the export. 

> [!NOTE] 
>#### Exporting forms with more than 300,000 responses: 

API is encouraged for forms with a high volume of responses. Please [visit our documentation site for more information](https://touchpoints.digital.gov/api-overview/). 

### Tagging (spam) Responses:

Although we can’t prevent spam submissions, we encourage you to manage spam responses by using the tagging feature within the “Responses” Tab. Please visit [our wiki for more instructions on tagging responses.](https://github.com/GSA/touchpoints/wiki/Tagging-responses)
