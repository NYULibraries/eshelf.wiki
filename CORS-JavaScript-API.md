The e-Shelf application has a CORS JavaScript API intended to allow external systems
to save records to the current user's e-Shelf.

# AngularJS API

If you want to connect ExLibris Primo new UI (in AngularJS) you can use the following package:

https://github.com/NYULibraries/primo-explore-nyu-eshelf

# Traditional CORS API

## Usage
Put this code at the bottom on of your page

```
    <script type="text/javascript">
      var _eshelf = _eshelf || [];
      (function() {
        var t   = document.createElement('script');
        t.type  = 'text/javascript';
        t.async = true;
        t.id    = 'eshelf-records-controller';
        t.setAttribute('data-eshelf-external-system', 'your external system');
        // t.setAttribute('data-eshelf-selector', 'your optional selector string');
        // t.setAttribute('data-eshelf-record', 'your optional record function name');
        // t.setAttribute('data-eshelf-success', 'your optional ajax success function name');
        // t.setAttribute('data-eshelf-error', 'your optional ajax error function name');
        // t.setAttribute('data-eshelf-user', 'boolean indicating if we have a user or not, defaults to false');
        // t.setAttribute('data-eshelf-institution', 'your current institution string, defaults to NYU');
        // t.setAttribute('data-eshelf-login-url', 'your URL string for logging in');
        t.src = 'https://eshelf.library.nyu.edu/assets/records.js';
        var s = document.getElementsByTagName('script')[0];
        s.parentNode.insertBefore(t, s);
      })();
    </script>
```

### Data Attributes
The JavaScript Records API is configured via data attributes.
Data attributes are namespaced by with eshelf, e.g `"data-eshelf-external-system"="primo"`

#### Script Tag
Required data attributes

  - external-system: external system being used

Optional data attributes

  - user: boolean indicating if this is a logged in user
  - institution: current institution string
  - login-url: URL string for logging in
  - selector: selector for eshelf elements
  - record: function that returns a record given a target
  - success: callback function that gets called by the records controller on success
  - error: callback function that gets called by the records controller

#### Input Tag
The input tag must be a checkbox (for now).

  - external-id: the external (to eshelf) id of this record

Example:

```
    <span>
      <input id="uniqueId" type="checkbox" data-eshelf-external-id="nyu_aleph002362325">
      <label for="uniqueId">Add to e-Shelf</label>
    </span>
```

## Record Function and Class
If you want to define your own record function, your will need to create new `Record` objects with

```
    function customRecord(externalSystem, target) {
      // Gather your custom attributes
      my = {
        externalId: 'customExternalId',
        // Citero from format
        // https://github.com/NYULibraries/citero-jruby#usage-details
        format: "custom_format",
        // Raw data, e.g. the XML or JSON of your format
        data: "{custom: data}"
        title: "Custom title",
        author: "Custom author"
        ...
      };
      // Create a new Record
      record = new window.eshelf.Record({
        external_system: externalSystem,
        external_id: my.externalId,
        format: my.format,
        data: my.data,
        title: my.title,
        author: my.author,
        url: my.url,
        content_type: my.content_type,
        title_sort: my.title
      });
      // Return the record
      return record;
    }
```

## Success and Error Functions
You can create your own success and error functions with the signature `(data, status, targets)`
where data and status are the standard jQuery joints and targets is a jQuery object of the elements
in question.

These functions are called on initialization and record toggling.

The context (`this`) of the functions is the RecordsController.
