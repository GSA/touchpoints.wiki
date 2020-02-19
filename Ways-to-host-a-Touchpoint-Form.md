Touchpoint forms can now be hosted in 2 basic ways; 4 total variations.

Delivery methods include:

* The form is hosted at the Touchpoints site: https://touchpoints.app.cloud.gov
* Inline - with a script tag, render a Touchpoint inline into an element on an existing webpage
* Modal - with a script tag, render a Tab button in the lower corner of an existing webpage that pops a modal with the Touchpoint
* Custom Button modal - with a script tag, open a Touchpoint modal window via an existing button on a webpage

## Deploy a form inline in your website

In Touchpoints:

1. Create a Form, selecting `Inline` for the Delivery Method, and for Element Selector, enter the html id of an element on your webpage, eg: `form-goes-here` (see below).
1. Publish the form
1. Copy the `<script>` on the Form page

On your website:

1. Create an html element with an id, eg: `<div id="form-goes-here"></div>`
1. Add the `<script>` to your website

The script will load on your website, fetch the specific Touchpoint Forms's javascript from the Touchpoints server and render the form into the html element on your page with an id that matches the form's "Element Selector"

## Deploy a Touchpoint form as a modal on your site, and trigger it with a Tab

In Touchpoints:

1. Create a Form, selecting `Modal` for the Delivery Method
1. Publish the form
1. Copy the `<script>` on the Form page

On your website:

1. Add the `<script>` above to your website

The script will load on your website, fetch the specific Touchpoint Forms's javascript from the Touchpoints server and 1) render a tab in the bottom right corner of your webpage and 2) fetch the specific Touchpoint Forms's javascript from the Touchpoints server and render the Touchpoint into the a modal your page.

Clicking the tab makes the modal appear and the user can complete the Touchpoint.

## Deploy a Touchpoint modal using a button or custom trigger on your website

In Touchpoints:

1. Create a Touchpoint, selecting `Custom Modal Button` for the Delivery Method, and for Element Selector, enter the html id of an element on your webpage, eg: `touchpoint-button` (see below).
1. Publish the form
1. Copy the `<script>` on the Touchpoints page

On your website:

1. Create a clickable html element with an id, eg: `<button id="touchpoint-goes-here"></button>`
1. Add the Touchpoints `<script>`

The script will load on your website, fetch the specific Touchpoint form's javascript from the Touchpoints web server and render the form into a hidden modal that becomes visible when clicking on the Custom Button on your page with an id that matches the forms "Element Selector"


