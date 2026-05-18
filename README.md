# email-validation-api
Accurate email validation API 
# Real-Time Email Validation API with Node.js

Simple real-time email validation using the Gamalogic API.

This repository demonstrates how developers can verify email addresses instantly before user registration, lead submission, or email marketing campaigns.

---

# Why Email Validation Matters

Invalid and fake email addresses can cause:

* High bounce rates
* Fake SaaS signups
* Spam registrations
* Poor sender reputation
* Wasted marketing budgets

Using real-time email validation helps improve data quality and email deliverability.

---

# Features

✅ Email existence check
✅ SMTP verification
✅ MX record validation
✅ Disposable email detection
✅ Catch-all email detection
✅ Easy Node.js integration

---

# Node.js Integration Example

```js id="kvwn5r"
'use strict';

var https = require('https');

https.get({
    host: 'gamalogic.com',
    path: '/emailvrf/?emailid=test@example.com&apikey=YOUR_API_KEY',
},
function (res) {

    var json = '';

    res.on('data', function (chunk) {
        json += chunk;
    });

    res.on('end', function () {
        console.log(JSON.parse(json));
    });

});
```

---

# Example Response

```json id="t8u8q0"
{
  "status": "Valid",
  "email": "test@example.com",
  "domain": "example.com",
  "mx_records": true,
  "disposable": false,
  "catch_all": false
}
```

---

# Installation

Clone this repository:

```bash id="l4qszf"
git clone https://github.com/yourusername/repository-name.git
```

Run the project:

```bash id="oq5fyl"
node app.js
```

---

# Use Cases

* SaaS signup validation
* Lead generation forms
* CRM email verification
* Email marketing list cleaning
* Registration spam prevention

---

# API Documentation

Website:
https://gamalogic.com/

API:
https://gamalogic.com/api/

---

# Contributing

Suggestions and improvements are welcome.

Feel free to open issues or submit pull requests.



#email-validation #nodejs-api #smtp-validation #email-verification #developer-tools #saas #api
