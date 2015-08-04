# Webtasks for the builder: Integrate Auth0, Mailgun, Twilio
If you have managed to stay awake for just shorter periods of time in recent years, you will have noticed the proliferation and disparitemaily of software services available to the builder of applications.

And these services all have APIs for you to feast on. Build an application and use a service for payments, email, PDF generation, customer feedback - and, of course, one for authentication. 

In most cases you will orchestrate and integrate these disparate services through your own application code, calling on APIs and setting up web hooks for notifications. 

But sometimes you really just want to have one service hook into the next without having to host and operate the often rather small piece of integration logic. 

If that's you, read on. With the introduction of the new innovative concept of [webtasks](https://webtask.io/) you may just do that. 

### Webtasks you say?

Webtasks and the supporting infrastructure by Auth0 provide a very elegant way to run your code without deployment or hosting. Write your, Javascript, code and generate 

![Run code with an HTTP call. No provisioning. No deployment.](./webtasks.png)

You don't have to understand the more technical aspects of webtasks to read on. But if you are concerned about security, or just want to enjoy a piece of cool tech, go the [web site](webtask.io) and try it out. Start with the great [conceptual introduction](https://webtask.io/docs/how).

To prepare a profile for setting up web tasks install and initialize the webtask command line client:

```
sudo npm install -g wt-cli
wt profile init --profile sms-profile your@email.com
```

## Make Auth0 work with SMS for password reset

In order to illustrate the the concept of "hands free" integration, consider extending Auth0's capabilities for account verification and password reset with text messaging, SMS:

- Your web site allows users to sign up with a username and password of their own choosing. 
- Your users may provide either an email or a mobile phone number for password reset.

The _database connection_ (a built-in account store) in Auth0, though, is built around email as the vehicle of communication.  So we need a way to let make Auth0 do email, unknowingly, while converting some of these emails into text messages (SMS).

## Auth0, Mailgun, Twilio - and Webtasks - play nice

The image below illustrates who Auth0, Mailgun, and Twilio should be hooked up in order to provide the SMS capabilities. The numbers reference the list below, and the red, dotted lines are those that, as we will see, require webtasks. (Numbers in parateses reference the list below.)

![Service orchestration](./services.png) 

1. If a user registers with a phone number instead of an email, create an Auth0 user account with and email formatted something like this: `acme+4512345678@sms.mydomain.com`. The plus sign and the digits form the embedded, in this case Danish, phone number. 
2. Auth0 sendes out account and password verification emails as always, not aware of these pseudo email addresses
3. Mailgun is configured with a the domain `sms.mydomain.com` and a dedicated route to intercept and store messages to these specialized email addresses
4. When intercepted Mailgun _should_ extract the phone number from the `To` field of the email, generate an appropriate text, and use Twilio to send out the text to the extracted phone number
5. Twilio sends out the message, e.g. "_Respond with YES if you have just set up an account with ACME Inc._"
6. The user receives the text message, and immediately responds as instructed
7. Twilio receives the message and _should_ now locate the corresponding original Auth0 email message, extract the verification link, and issue a GET request to that link.
8. Once Auth0 receives the verification request, the new account, or the new password, is activated

## Pseudo email addresses and Mailgun routing
Our otherwise irrelevant application registraters a new user through the Auth0 API. As the user has only provided a mobile phone number, the application constructs a pseudo email address from the phone number following a predefined format.

Auth0 will send out a verification email to the provided email address constructed to contain the phone number. The email is sent to a Mailgun managed domain, in our example `sms.mydomain.com`. This domain is then set up with a Route as illustrated below.

![Mailgun route](./RoutesMailgun.png)

The important part is the routing action where the webtask is activated. On an recipient match, the action stores the message triggers a post of the entire message to our webtask.

## Webtask'ing the Mailgun to Twilio integration 

As indicated in the above diagram, step 4 must extract the number, and send a message via Twilio. As Mailgun supports only a simple webhook, and Twilio has no direct API hookable straight from Mailgun, a web task is introduced to extract the phone number from the message recipient field and then sends an SMS through the Twilio API.

The webtask receives both its configuration data and the posted data in the context object (as well as any query string parameters).

```javascript
// Auth0's web task infrastructure supports a wide range of Node.js modules
var twilio = require('twilio'); 

module.exports = function(context, callback) {
    var twilio_sid = context.data.twilio_sid;
    var twilio_key = context.data.twilio_key;
    var twilio_number = context.data.twilio_number;
    var pwd_sms_body = context.data.pwd_sms_body;
    var reg_sms_body = context.data.reg_sms_body;

    var phone = phoneFromEmail(context.data.To);
    
    // ... 
    
    var client = new twilio.RestClient(twilio_sid, twilio_key);
    client.messages.create({
        to: phone,
        from: twilio_number,
        body: registration ? reg_sms_body : pwd_sms_body,
    }, function(err, message) { /* ... */ }
    
    // ... 
    callback(null);
}
```

This code is then fed to the webtask command line tool, `wt` to install the code together with the configuration parameters and an access token from the webtask profile:

```
wt create SendVerificationSMS.js -p sms-profile \
    --secret twilio_key=<SECRET KEY> \
    --secret twilio_sid=<SUBSRIPTION ID> \
    --param twilio_number=<PHONE NUMBER> \
    --param pwd_sms_body="Your password has changed. Reply with YES to verify" \
    --param reg_sms_body="You have registered for an account. Reply YES to verify"
```


![Twilio number](./TwilioNumbers.png)
