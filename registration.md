### registration

* This LWC is displayed on the gameApp LWC



* registration Component Bundle:
> * registration.js
> * registration.html
> * registration.css



* registration.js:
> * Defines a function (shortMobileAppUrl) which gets the minified URL and changes it ever so slightly.

* registration.html : 
> * References shortMobileAppUrl function from js controller, which makes the Url display
> * Also references the qrCode LWC, which displays the QR code that players can use to join a quiz

* registration.css : 
> * .mobile-url controls the styling for the minified URL
> * .qr controls the styling for the displaying of the qrCode LWC