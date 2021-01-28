## Touchpoints API

Touchpoints API requires an api.data.gov API Key.
If you have an existing [api.data.gov](https://api.data.gov) API key, enter it on your Touchpoints profile page. 

The API gateway is: https://api.gsa.gov/analytics/touchpoints/

There are 2 versions of the API:

1. Version 0 (BETA) - /api/v0/
1. Version 1 - /api/v1/

Requests through this gateway are routed to the Touchpoints app at /api/v0/*.

##### Available API endpoints

* `GET /api/v1/forms`
* `GET /api/v1/forms/:id` - also returns responses

##### Example Requests

https://api.gsa.gov/analytics/touchpoints/forms.json
https://api.gsa.gov/analytics/touchpoints/forms/FORM-SHORT-UUID.json

In production, the API_KEY should be passed using the header `X-Api-Key` as described [here](https://api.data.gov/docs/api-key/).

For a quick test, try https://api.gsa.gov/analytics/touchpoints/forms.json?API_KEY=YOUR-API-DATA-GOV-KEY

### Feedback regarding this API

Please provide feedback at feedback-analytics@gsa.gov, or to the feedback form at https://touchpoints.digital.gov, or https://github.com/gsa/touchpoints/issues/new.