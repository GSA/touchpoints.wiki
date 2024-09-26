The Touchpoints web application leverages several components; listed below.

## In Cloud.gov

<table>
    <tr>
        <th>Component</td>
        <th>App or Service</td>
        <th>Type</td>
        <th>Role</td>
        <th>Configuration</td>
    </tr>
    <tr>
        <td>Touchpoints app</td>
        <td>App</td>
        <td>Ruby/Rails app</td>
        <td>The main Touchpoints web app</td>
        <td></td>
    </tr>
    <tr>
        <td>Sidekiq worker</td>
        <td>App</td>
        <td>Ruby/Rails app</td>
        <td>Runs async tasks for the web app</td>
        <td></td>
    </tr>
    <tr>
        <td>Database</td>
        <td>Service</td>
        <td>Postgres DB</td>
        <td>Touchpoints database</td>
        <td></td>
    </tr>
    <tr>
        <td>Redis</td>
        <td>Service</td>
        <td>Redis</td>
        <td>Provides queuing and caching</td>
        <td></td>
    </tr>
    <tr>
        <td>Public S3</td>
        <td>Service</td>
        <td>Public S3 bucket</td>
        <td>Stores organization logos and customized graphic assets for forms</td>
        <td></td>
    </tr>
    <tr>
        <td>Private S3</td>
        <td>Service</td>
        <td>Private S3 bucket</td>
        <td>Stores uploaded reports and exported files for user download</td>
        <td>A lifecycle configuration has been applied to this bucket, which deletes exported files once the user has had a chance to download them.
<br/><code>{
  "Rules": [
    {
      "ID": "expire-temporary-files",
      "Filter": {
        "Prefix": "temporary_files/"
      },
      "Status": "Enabled",
      "Expiration": {
        "Days": 1
      }
    }
  ]
}</code><br />
Configuration changes require the help of a cloud.gov admin.
</td>
    </tr>
</table>

## In TTS-managed AWS (account: gsaoppprod)

<table>
    <tr>
        <th>Component</td>
        <th>App or Service</td>
        <th>Type</td>
        <th>Role</td>
        <th>Configuration</td>
    </tr>
    <tr>
        <td>AWS SES</td>
        <td>Service</td>
        <td>Amazon Simple Email Service</td>
        <td>Sends emails</td>
        <td>SES event publishing is enabled for the <code>touchpoints.digital.gov</code> identity. Notifications for hard bounces, complaints, rejects, rendering failures, and subscriptions will be mailed to the team email list.</td>
    </tr>
</table>


## Supporting Services

* GitHub - code version control
* CircleCI - continuous integration
* Google Analytics - client side web analytics
* New Relic - uptime monitoring AND application performance monitoring and reporting
* Snyk - dependency scanning


To see how these things fit together and how to get them running, see [Local Development](./Local-Development).
