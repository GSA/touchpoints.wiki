This page describes how a Touchpoints form works and how embedding a form interacts with your website.

Alternatively, a Touchpoint can be hosted on the site itself, alleviating the need to embed a form on your website.

### How to include a Toucphoint form on my web page?

After publishing a form, a script will be displayed. Copy the script to your page. When your webpage loads, this script will also load. Read the next section learn about what happens in the script.

```
<script src="https://touchpoints-demo.app.cloud.gov/touchpoints/776439e8/js" async></script>
```

### What happens in the script?

When the javascript loads, a [function](https://github.com/GSA/touchpoints/blob/develop/app/views/components/widget/_fba.js.erb#L4) called `FBAform()` is written to the webpage's DOM, followed by [a call to the function](https://github.com/GSA/touchpoints/blob/develop/app/views/components/widget/_fba.js.erb#L463).

1. Specify the formOptions. Only modalButtonText for now.
1. create a new FBAForm object and pass it the document, window. Then initiate it with your Form Options.

```
var formOptions = {
  'modalButtonText': "How can we improve this site?"
};

var touchpointFormName = new FBAform(document, window).init(formOptions);
```

The following markup is appended onto the current page:

![](./assets/touchpoints-form-markup.jpg)
