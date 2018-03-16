To actually be able to authenticate in some manner with ooth, you need to install a plugin.

## Guest

### Server

This is a very simple plugin that allows anyone to just create a guest session. Each time a new user is created.

```js
const oothGuest = require('ooth-guest')
ooth.use('guest', oothGuest())
```

This will register route `<ooth>/guest/register` which you can call with OothClient to start a session (integrated) or get a JWT (standalone).

### Client

To create a guest session:

```js
const user = await ooth.authenticate('guest', 'register')
```

## Local

This one is a doozy. It handles all the details of local authentication, i.e. the creation of username/email/password accounts, the handling of email verification, forgotten passwords and so on.

### Server

```js
const oothLocal = require('ooth-local')
ooth.use('local', oothLocal({
    onRegister({email, verificationToken, _id}) {
        // handle registration
    }
    onGenerateVerificationToken({email, verificationToken, _id}) {
        // handle when someone requested a verification token
    }
    // many more
}))
```

#### Sending Emails

`ooth-local` still requires you to deal with the handling of key events (i.e. the sending of emails). This is where `ooth-local-emailer` comes in that sends some minimal functional emails. You still need to define an actual method to send emails, for example:

```js
const mailcomposer = require('mailcomposer')
const Mg = require('mailgun-js')
const Mailgun = Mg({
    apiKey: 'XXX',
    domain: 'XXX',
})
function sendMail({from, to, subject, body, html}) {
    return new Promise((resolve, reject) => {
        const mail = mailcomposer({
            from,
            to,
            subject,
            body,
            html
        })
        mail.build((e, message) => {
            if (e) {
                return reject(e)
            }
            Mailgun.messages().sendMime({
                to,
                message: message.toString('ascii')
            }, (e, r) => {
                if (e) {
                    return reject(e)
                }
                resolve(e)
            })
        })
    })
}
```

you then register your local strategy like this:

```js
const oothLocal = require('ooth-local')
const oothLocalEmailer = require('ooth-local-emailer')
ooth.use('local', oothLocal(oothLocalEmailer({
    from: 'info@example.com',
    siteName: 'My Example Site', // will appear in emails
    sendMail,
}))
```

`oothLocalEmailer` also takes optional `urls` and `translations` objects that allows you to overwrite the structure of redirect urls (e.g. the password reset url) or of the whole emails.

### Client

#### Register

```js
await ooth.method('local', 'register', {
    email,
    password
})
```

#### Login

```js
const user = await ooth.authenticate('local', 'login', {
    username, // can also be an email
    password,
})
```

#### Verify email

```js
await ooth.method('local', 'verify', {
    token, // verification token
    userId,
})
```

#### Set email

```js
await ooth.method('local', 'set-email', {
    email
})
```

#### Generate verification token (to send new verification email)

```js
await ooth.method('local', 'generate-verification-token')
```

#### Set username

```js
await ooth.method('local', 'set-username', {
    username,
})
```

#### Change password

```js
await oothClient.method('local', 'change-password', {
    password,
    newPassword
})
```

#### Forgot password

```js
await oothClient.method('local', 'forgot-password', {
    username, // can be email
})
```

#### Reset password

```js
await oothClient.method('local', 'reset-password', {
    userId,
    token,
    newPassword,
})
```

## Facebook

### Server

```js
const oothFacebook = require('ooth-facebook')
ooth.use('facebook', oothFacebook({
    clientID,
    clientSecret,
}))
```

#### Client login

See [this component](https://github.com/nmaro/staart/blob/master/packages/staart/src/components/login-facebook.js)

## Google

### Server

```js
const oothGoogle = require('ooth-google')
ooth.use('google', oothGoogle({
    clientID,
    clientSecret,
}))
```
#### Client

See [this component](https://github.com/nmaro/staart/blob/master/packages/staart/src/components/login-google.js)

## Setting Profile Data

### Server

The `ooth-profile` package is not there to log in or register, but to simply define some user fields that the user can set.

```js
const oothProfile = require('ooth-profile')
ooth.use('profile', oothProfile({
  fields: {
    firstName: {
    },
    lastName: {
    },
    age: {
      validate(value, user) {
        if (Number.isNaN(value)) {
          throw new Error(`Age is not a number: ${value}.`)
        }
        if (value < 0 || value > 150) {
          throw new Error(`Age out of bounds ${value}.`)
        }
      },
    },
}))
```

### Client

With `ooth-profile` set up on the server.

```js
await oothClient.method('profile', 'update', {
  firstName: 'John',
  lastName: 'Smith',
  age: 20,
}
```

## Managing user roles

### Server

```js
const oothRoles = require('ooth-roles')
ooth.use('roles', oothRoles())
```
Only users with the role `admin` can set roles, so you need to bootstrap the system by setting a role manually, e.g. with mongodb:

```js
db.collection('users').update({
  _id: ObjectId('XXX'),
}, {
  $set: {
    roles: ['admin'],
  }
})
```
#### Client

With `ooth-roles` set up on the server. You need to have the role 'admin' to be able to do it:

```js
await oothClient.method('roles', 'set', {
  userId: 'XXX',
  roles: ['editor', 'author'], // will overwrite all previous roles the user had
})
```
