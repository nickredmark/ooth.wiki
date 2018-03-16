Welcome to the ooth documentation.

## What is Ooth

Ooth is a series of javascript libraries to help you manage user accounts.

## Architecture

Ooth has 2 main components: the Ooth Server and the Ooth Client.

* The Ooth Server resides on the serverside and manages user authentication, account and session data.
* The Ooth Client resides in the client code and performs authentication and other requests to Ooth Server.

There are two main ways Ooth can be used: *standalone* or *integrated*.

### Integrated Ooth

Integrated ooth is imported in your server code (e.g. an express server). When the client authenticates to Ooth server,
it creates a cookie-based session that is shared with the rest of the server code.

![Integrated Ooth](images/integrated.png "Integrated Ooth")

### Standalone Ooth

Standalone ooth runs as a microservice, independently of any API you might be using. When you authenticate towards standalone ooth,
additionally to creating a cookie-based session it will provide a JWT to Ooth client, which then uses it to authenticate towards the
API it needs to connect to.

![Standalone Ooth](images/standalone.png "Standalone Ooth")

## Ooth Server

### Server app

To set up ooth server you need to create a server app, e.g. `express`:

```js
const express = require('express')
const app = express()
```

You need to add session middleware:

```js
const session = require('express-session')
app.use(session({
    name: 'api-session-id',
    secret: 'XXX',
    resave: false,
    saveUninitialized: true,
}))
```

`secret` can be any long randomly generated string.

If the client is going to run on another port than the ooth server, enable cors:

```js
const corsMiddleware = cors({
    origin: 'http://localhost',
    credentials: true,
    preflightContinue: false
})
app.use(corsMiddleware)
app.options(corsMiddleware)
```

### Ooth

If ooth is *integrated* in your API, initialize it like this:

```js
const Ooth = require('ooth')
const ooth = new Ooth({
    path: '/auth',
})
```

otherwise, if it is *standalone*, initialize it like this:

```js
const Ooth = require('ooth')
const ooth = new Ooth({
    standalone: true,
    sharedSecret: 'XXX',
})
```

`sharedSecret` can be any long randomly generated string. When using ooth as standalone, this needs to be shared with the API that receives and has to decode the Ooth-generated JWT.

### Ooth backend

You also need to add a backend to ooth to allow it to communicate with some form of storage, e.g. `ooth-mongo`.

```js
const {MongoClient, ObjectId} = require('mongodb')
const OothMongo = require('ooth-mongo')
oothMongo = new OothMongo(db, ObjectId)
```

### Plugins

To actually be able to authenticate in some manner with ooth, you need to install a plugin. See [[plugins]].

### Start Ooth

With the server app and the backend you can start ooth:

```js
await ooth.start(app, oothMongo)
```

Then you can start the application:

```js
app.listen(3000, () => {
    console.log('Online!')
})
```

Your app should now be online, and ooth should be available at the route you defined, e.g. if you open `http://localhost:3000/auth` you should get a list of registered plugins and their routes.

## Securing an API

You set up Ooth Server, now it's time to secure your API.

### Establishing a session

If your API is provided by the same express app used by ooth (*integrated*), the user object will automatically be injected in the session. **Nothing to do here.**

If, on the other hand, you are using ooth as a *standalone* microservice, you need to set up the API to receive the JWT and create the session.

We'll assume the API is another express app. Here too, you need to enable cookie-based session:

```js
app.use(session({
    name: 'api-session-id',
    secret: 'XXX', // a long random string
    resave: false,
    saveUninitialized: true,
}))
```

If the client runs on another port than the api, enable cors:

```js
const corsMiddleware = cors({
    origin: 'http://localhost',
    credentials: true,
    preflightContinue: false
})
app.use(corsMiddleware)
app.options(corsMiddleware)
```

Additionally, add the functionality to log in with a JWT (and log out):

```js
const passport = require('passport')
const JwtStrategy = require('passport-jwt).Strategy
const ExtractJwt = require('passport-jwt).ExtractJwt
app.use(passport.initialize())
app.use(passport.session())
passport.serializeUser((userId, done) => done(null, userId))
passport.deserializeUser((userId, done) => done(null, userId))
passport.use('jwt', new JwtStrategy({
    secretOrKey: 'XXX', // this should be the sharedKey you used in the ooth config
    jwtFromRequest: ExtractJwt.fromAuthHeaderWithScheme('jwt'),
}, (payload, next) => {
    if (!payload.user ||!payload.user._id || typeof payload.user._id !== 'string') {
        console.error(payload)
        return next('Malformed token payload.')
    }
    return next(null, payload.user._id)
}))
app.post('/login', passport.authenticate('jwt', (req, res) => {
    res.send({
        user: {
            _id: req.user
        },
        message: 'Logged in successfully.',
    }),
}))
app.post('/logout', (req, res) => {
    req.logout()
    res.send({
        message: 'Logged out successfully.',
    }),
})
```

### Express Routes

The user object is added to the request by the session middleware:

```js
app.get('/data', (req, res) => {
    if (req.user) {
        // user is authenticated
    } else {
        // user is not authenticated
    }
})
```

### Apollo GraphQL server

To have access to the user id in apollo server, inject it into the context:

```js
app.use('/graphql', bodyParser.json(), graphqlExpress((req, res) => {
    return {
        schema, // your graphql schema, see apollo documentation
        context: { userId: req.user && req.user._id }
    }
}))
```

You can then, in a resolver, react like this:

```js
const resolvers = {
    Query: {
        me: async (root, args, {userId}) => {
            if (!userId) {
                return null;
            }
            return {
                _id: userId,
            }
        }
        data: async (root, args, {userId}, info) => {
            if (!userId) {
                throw new Error('User not logged in.')
            }

            // return data
        }
    }
}
```

## Ooth client

On the client side, you need `ooth-client`.

If ooth is integrated, set it up like this:

```js
const OothClient = require('ooth-client')
const ooth = new OothClient({
    oothUrl: 'http://localhost:3002/auth',
    standalone: false,
})
```

If it is standalone, set it up like this:

```js
const OothClient = require('ooth-client')
const ooth = new OothClient({
    oothUrl: 'http://localhost:3002/auth',
    apiLoginUrl: 'http://localhost:3002/login', // Ooth will send the JWT to this url
    apiLogoutUrl: 'http://localhost:3002/logout',
    standalone: false,
})
const status = await ooth.start()
```

### Fetch the current user status

```js
const status = await ooth.status()
```

### Subscribing to the user object

To react to changes in user status (login/logout), subscribe to the user object like this:

```js
const subscription = ooth.user().subscribe(user => {
    console.log('User is', user)
})
```

To unsubscribe:

```js
subscription.dispose()
```

### Logging out

```js
await ooth.logout()
```

### Using plugins

Check out [[plugins]]

### React

`ooth-client-react` provides higher-order-component that takes care of subscribing to the user object and rerendering, and injecting the user into the context.

#### Provider

Add the provider somewhere close to the root of your app:

```js
const {OothProvider} = require('ooth-client-react')

const App = () => (
    <OothProvider client={ooth}>
        // your app
    </OothProvider>
)
```

#### Getting user from context

```js
const {withUser} = require('ooth-client-react')
const MyPureComponent = ({user}) => (
    <p>Your id is {user._id}</p>
)
const MyComponent = withUser(MyPureComponent)
```

#### Getting ooth client from context

```js
const {withOoth} = require('ooth-client-react')
class RegisterComponent extends React.Component {
    render() {
        return (
            <form onSubmit={e => {
                e.preventDefault()
                return this.props.oothClient.authenticate('local', 'login', {
                    username: this.loginEmail.value,
                    password: this.loginPassword.value,
                }).catch(e => {
                    alert(e.message)
                })
            }}>
                <div><label>E-Mail <input ref={ref => this.loginEmail = ref} id="register-email" type="email"/></label></div>
                <div><label>Password <input ref={ref => this.loginPassword = ref} id="register-password" type="password"/></label></div>
                <button>Register</button>
            </form>
        )
    }
}
const Register = withOoth(RegisterComponent)
```

### Next.js

The above pattern of embedding a `ooth-client-react` provider in your page components won't work with next.js server rendering. You need to handle that stuff in next.js genius function `getInitialProps`. Luckily there is a function that handles that for you: `ooth-client-react-next`.

```
// I recommend keeping these two lines along with the initialization of the ooth client in a separate file
// You will need to wrap every page with this provider
// If the wrapped child implements `getInitialProps` the wrapper will take care of calling it
const withOothNext = require('ooth-client-react-next')
const withOothNextProvider = withOothNext(ooth)

const PageComponent = () => <p>Hello World</p>
const Page = withOothNextProvider(PageComponent)
export default Page
```

Note: Ooth can't be used standalone with next.js. In fact, client, api and next.js server need to run in the same process to work.

## Staart

Do you need readymade UI components, or even a whole starter boilerplate that integrates all of the above? Check out [staart](https://github.com/nmaro/staart).