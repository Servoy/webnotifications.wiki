Welcome to the webnotifications wiki!

# Introduction
The package provides services for the display of notification messages. The first release of the Web Notifications package provide notifications based on the JQuery library Toastr.

#Toastr
Read more about the Toastr notifications at https://github.com/CodeSeven/toastr.

```javascript
var options = {
  "closeButton": false,
  "newestOnTop": false,
  "positionClass": "toast-top-full-width",
  "showDuration": "300",
  "hideDuration": "1000",
  "hideEasing": "linear",
  "showMethod": "fadeIn",
  "hideMethod": "fadeOut",
  "progressBar": false
}

plugins.webnotificationsToastr.info("This is my first notification", "Hello Toastr", options);
```
