
We use twillio for sms notification and nodemailer for email !!!

##################### Twillio###############################
Twilio resources are represented as JavaScript object, e.g. Twilio.SMS and operations on those resources are performed via functions that are properties of those objects, e.g. Twilio.SMS.create

Installation

The easiest way to install twilio-node is from NPM. You can run the below command to install the library:
npm install -g twilio

Testing your installation

Try sending yourself an SMS message, like this:

sendSms.js

`   // Your accountSid and authToken from twilio.com/user/account`

   `var accountSid = 'AC32a3c49700934481addd5ce1659f04d2';`

   `var authToken = "{{ auth_token }}";`

   `var client = require('twilio')(accountSid, authToken);`
 
   `client.messages.create({`

       `body: "Jenny please?! I love you <3",`

       `to: "+14159352345",`

       `from: "+14158141829"`

   `}, function(err, message) {`

       `process.stdout.write(message.sid);`

   `});`

Using the Module

Refer to the twilio-node specific documentation for details about the functions contained in the module.

Handling Exceptions

If the Twilio API returns a 400 or a 500 level HTTP response, the twilio-node library will include information in the error parameter of the callback. 400-level errors are normal during API operation ("Invalid number", "Cannot deliver SMS to that number", for example) and should be handled appropriately.

`var twilio = require('twilio');`

`var client = new twilio.RestClient(accountSid, authToken);`
 
`client.messages.create({`

    `to:'+16512223344',`

    `from:'TWILIO_NUMBER',`

    `body:'Hello World'`

`}, function(error, message) {`

    `if (error) {`

        `console.log(error.message);`

    `}`

`});`

##################### Node Mailer###############################
Send e-mails from Node.js – easy as cake! :cake::email:
Installation
Install through NPM

npm install nodemailer
Usage
Include the module

`var nodemailer = require("nodemailer");`

An e-mail can be sent with sendMail(mailOptions[, callback]) command

`transport.sendMail(mailOptions, callback);`

Where

transport is a transport object created from the nodemailer.createTransport method
mailOptions defines the e-mail (set its subject, body text, receivers etc.), see E-mail Message Fields for details
callback is the callback function that will be run after the e-mail is sent or the sending failed (see Return callback for details)
Setting up a transport method
Before you can send any e-mails you need to set up a transport method. This can be done with nodemailer.createTransport(type, options) where type indicates the transport protocol and options defines how it is used.

`var transport = nodemailer.createTransport("SMTP", {smtp_options});`

The same transport object can and should be reused several times.

When the transport method is defined, it can be used to send e-mail with sendMail

`var transport = nodemailer.createTransport("SMTP", {smtp_options});`

`transport.sendMail({`

    `from: "sender@tr.ee",`

    `to: "receiver@tr.ee"`

    `...`
`});`

This is a complete example to send an e-mail with plaintext and HTML body

var nodemailer = require('nodemailer');

`// create reusable transporter object using the default SMTP transport`

`var transporter = nodemailer.createTransport('smtps://user%40gmail.com:pass@smtp.gmail.com');`

`// setup e-mail data with unicode symbols`

`var mailOptions = {`

    `from: '"Fred Foo 👥" <foo@blurdybloop.com>', // sender address`

    `to: 'bar@blurdybloop.com, baz@blurdybloop.com', // list of receivers`

    `subject: 'Hello ✔', // Subject line`

    `text: 'Hello world 🐴', // plaintext body`

    `html: '<b>Hello world 🐴</b>' // html body`

`};`

`// send mail with defined transport object`

`transporter.sendMail(mailOptions, function(error, info){`

    `if(error){`

        `return console.log(error);`

    `}`
    `console.log('Message sent: ' + info.response);`

`});`

To use Gmail you may need to configure "Allow Less Secure Apps" in your Gmail account unless you are using 2FA in which case you would have to create an Application Specific password. You also may need to unlock your account with "Allow access to your Google account" to use SMTP.

