#### Quick Links

- [Introduction](#introduction)
- [Philosophy](#philosophy)
- [Overview](#overview)
  - [Client-server Approach](#client-server-approach)
  - [Persistence](#persistence)
  - [Internationalization and Localization](#internationalization-and-localization)
- [The Backend](#the-backend)
  - [Database Server](#database-server)
  - [Web Server](#web-server)
  - [Security](#security)
    - [Cross-origin Resource Sharing (CORS)](#cross-origin-resource-sharing-cors)
    - [Code Injection](#code-injection)
    - [SQL Injection](#sql-injection)
    - [Cross-site Scripting (XSS)](#cross-site-scripting-xss)
    - [Cross-site Request Forgery (CSRF)](#cross-site-request-forgery-csrf)
    - [Password Security](#password-security)
    - [Authentication](#authentication)
    - [Third Party Authentication](#third-party-authentication)
  - [Debuging](#debuging)
  - [Validation](#validation)
  - [TDD/BDD Approach and Testing](#tdd-bdd-approach-and-testing)
- [The Front End](#the-front-end)
  - [Frontend Development Framework](#frontend-development-framework)
  - [Frontend Design](#rrontend-design)
  - [Design Paradigm](#design-paradigm)

## Introduction

4members is an open source project implementing a membership management
for clubs and associations. It is designed to be served from the cloud
but can also be self-hosted if you prefer that approach.

This page provides information about the server-side and client-side
software stacks used and the various concepts, like for instance
internationalization and localization and authentication or seccurity in
general.

## Philosophy

Since 4members is an open source project and the software runs under an
MIT license building bricks from bottom to top rely on open source software,
tools, services, methodologies and techniques. We try to use open source
standards as much as possible to the benefit of the open souce community and
its members.

## Overview

### Client-server Approach

The overall architecture of 4members follows a client-server approach and is
microservices based. The backend provides services through a well defined
GraphQL API. Versioning will at least initially not be applied to the API.
We will rather have an evolving API approach where new functionality is
added not corrupting available funtionality and thus granting backwards
compatibility.

The decision to use Node (and NPM) on the server was well thought over and
chosen in order to be able to use Javascript on the server side as well as
on the client side in order to make life a little bit easier for developers
working on both ends.

That's also the reason why we decided on implementing data access methods
completely in Javascript on Node and forget about stored procedures in the
underlying PostgreSQL (or MySQL) database. This may (or may not) have some
performance disadvantages. But the advantage of using Javascript as much as
possible should outweigh this handicap.

### Persistence

_**--- TO DO: ADJUST FOLLOWING SECTION DEPENDING ON WETHER MYSQL OR POSTGRESQL IS USED!!! ---**_
This said, we decided to use ProgreSQL DDL and `.sql` scripts to define
database objects over the use of respective Javascript libraries like Knex.js.
This of course contradicts the above mentioned statement of
using Javascript as much as possible. But we belieVe this to be an acceptable
exception to the rule. DDL is just perfect for the job on such a relational
database heavy project and offers major advantages, for instance if database
reorganization or migration is required.

Thus besides SQL and the PostgreSQL DDL no additional programming language
skills besides Javascript, CSS and HTML are required.

### Internationalization and Localization

Multi-language feature is supported by translations and services through the
database and appropriate backend services and libraries (i18n). Locales
support by according well established open-source libraries (i10n).

## The Backend

### Database Server

_**--- TO DO: ADJUST FOLLOWING SECTION DEPENDING ON WETHER MYSQL OR POSTGRESQL IS USED!!! ---**_
We decided on using a relational database in the back since a membership
management solution like 4members is a data-centric application. PostgreSQL
is used as persistent storage in the back. It is a widely used and accepted
database in the open source software arena. It’s been around for quite some
time and hence is very solid, stable and reliable. PostgreSQL has been ported
to most every unix dialect. It runs on Linux which is important to later be
deployed on (hopefully) free-of-charge servers in the cloud, like for instance
Zeit's Now, Surge.sh or Netlify.

### Web Server

_**--- TO DO: ADJUST DEPENDING ON FRAMEWORK USED!!! ---**_
Express on top of Node is used to serve HTTP-Requests coming over the network
(Internet). Nodemon is installed and used to restart
the server automatically whenever file changes are saved. Nodemon is used to
restart the node server automatically after changes.

### Security

#### Cross-origin Resource Sharing (CORS)

4members makes use of CORS that uses additional HTTP headers to let a user
agent gain permission to access selected resources from a server on a
different origin (domain) than the site currently in use. A user agent makes
a cross-origin HTTP request when it requests a resource from a different
domain, protocol, or port than the one from which the current document
originated.

#### Code Injection

Any possible code injections by the client, for instance in inputs on the
client front end, will be sanitized.

#### SQL Injection

All data access, no exception here, will go through a well defined
GraphQL API, so that native SQL code can not end up corrupting the security
of the database nor the whole system.

#### Cross-site Scripting (XSS)

XSS is about injecting javascript. See [Authentication](#authentication)
below for further details.

#### Cross-site Request Forgery (CSRF)

CSRF can be prevented by using synchronized token patterns. See
[Authentication](#authentication) below for further details.

#### Password Security

Passwords are hashed and compared by use of the well known and largely
accepted bcrypt library.

#### Authentication

Authentication is implemented using `jwtwebtoken`. The routes
`.../users/register` and `.../users/login`, when successfully authenticated,
return a bearer token that every consequent http request must provide in the
authorization section of the header. When provided the token is verfied by
an according express middleware (`AuthenticationHelpers.verifyToken()`) which
also puts the token into `req`, which can then be used to access the user's
id and username where needed.

Web Storage (localStorage/sessionStorage) is accessible through JavaScript
on the same domain. This means that any JavaScript running on your site will
have access to web storage, and because of this can be vulnerable to
cross-site scripting (XSS) attacks. And as a storage mechanism, Web Storage
does not enforce any secure standards during transfer. Whoever reads Web
Storage and uses it must do their due diligence to ensure they always send
the JWT over HTTPS and never HTTP.

On the other hand, Cookies, when used with the HttpOnly cookie flag, are
not accessible through JavaScript, and are immune to XSS. You can also set
the Secure cookie flag to guarantee the cookie is only sent over HTTPS.
This is one of the main reasons that cookies have been leveraged in the
past to store tokens or session data. Modern developers are hesitant to
use cookies because they traditionally required state to be stored on the
server, thus breaking RESTful best practices. Cookies as a storage mechanism
do not require state to be stored on the server if you are storing a JWT
in the cookie. This is because the JWT encapsulates everything the server
needs to serve the request.

However, cookies are vulnerable to a different type of attack: cross-site
request forgery (CSRF). A CSRF attack is a type of attack that occurs when
a malicious web site, email, or blog causes a user’s web browser to perform
an unwanted action on a trusted site on which the user is currently
authenticated. This is an exploit of how the browser handles cookies. A
cookie can only be sent to the domains in which it is allowed. By default,
this is the domain that originally set the cookie. The cookie will be sent
for a request regardless of whether you are on `galaxies.com` or
`hahagonnahackyou.com`. CSRF can be prevented by using synchronized token
patterns. This sounds complicated, but all modern web frameworks have
support for this.

When performing XHR requests, the \$http service reads a token from a cookie
(by default, XSRF-TOKEN) and sets it as an HTTP header (X-XSRF-TOKEN).
Since only JavaScript that runs on your domain can read the cookie, your
server can be assured that the XHR came from JavaScript running on your
domain.

You can make this CSRF protection stateless by including a xsrfToken JWT
claim:

```json
{
  "iss": "http://galaxies.com",
  "exp": 1300819380,
  "scopes": ["explorer", "solar-harvester", "seller"],
  "sub": "tom@andromeda.com",
  "xsrfToken": "d9b9714c-7ac0-42e0-8696-2dae95dbc33e"
}
```

_**Conclusion**: JWTs are an awesome authentication mechanism. They give you
a structured way to declare users and what they can access. They can be
encrypted and signed for to prevent tampering on the client side, but the
devil is in the details and where you store them. Stormpath recommends that
you store your JWT in cookies for web applications, because of the additional
security they provide, and the simplicity of protecting against CSRF with
modern web frameworks. HTML5 Web Storage is vulnerable to XSS, has a larger
attack surface area, and can impact all application users on a successful
attack._

#### Third Party Authentication

The decision to support authentication through third party accounts from
GitHub, Facebook, Twitter, LinkedIn & Co has yet to be taken.

### Debuging

_**--- TO DO: CHECK IF STILL VALID FOR THIS PROJECT!!! ---**_
Node module `debug` is used to toggle the debug output for different parts of
the server modules as well as the modules as a whole.

### Validation

_**--- TO DO: CHECK IF STILL VALID FOR THIS PROJECT!!! ---**_
The `express-validator` is used for data input validation. Validation routines
are put in express' middleware.

### TDD/BDD Approach and Testing

_**--- TO DO: CHECK IF STILL VALID FOR THIS PROJECT!!! ---**_
_**--- IT MIGHT RATHER BE JEST FOR UNIT TESTING AND CYPRESS FOR INTEGRATION TESTING!!! ---**_
[Mocha](https://mochajs.org/) and [Chai](http://www.chaijs.com/) are used for unit and integration testing. We decided to use Chai's assertion style `should`. The chain-capable BDD style provides an expressive language & readable format. Faker is used to produce seed data.
We heavily believe in unit and integration testing to produce reliable code. Mocha and Chai idealy support our BDD
approach of:

1. Write test
2. Run the test (it should fail)
3. Write code
4. Run the test (it should pass)

_**Hint**: Michael Herman wrote an interesting article about testing in Node
and Express. You can find it in his blog
(http://mherman.org/blog/2016/09/12/testing-node-and-express/#.Wu3LPtNuajQ)._

Use of several development and testing databases (besides production) is
enabled through the environment variable `NODE_ENV`.

## The Frontend

### Frontend Development Framework

_**--- TO DO: CHECK IF STILL VALID FOR THIS PROJECT!!! ---**_
_**--- FOR INSTANCE IF QUASAR IS USED ADJUST ACCORDINGLY!!! ---**_
Web frontend development is based on the Vue.js framework. Vue.js is one of
the more modern HTML, CSS and Javascript frameworks. It’s believed to have a
less steep learning curve and less complexity. Also, it is less restrictive
than Angular and less complex than the React library.

### Frontend Design

4members is a multi-user/multi-tenant application. In order to grow
functionality over time, development is divided into modules. Modules
should be clearly divisible in functionality and run pretty independently
from each other.

### Design Paradigm

4members is implemented as a Single Page Application (SPA).

Web frontend design has a tendency to change quickly because it is often
the only differentiation factor between solutions for the same purpose.
In the past, libraries like Twitter Bootstrap have been used largely, then
Material was more commonplace. These libraries may be a good choice for the
short term, but may become a bit of a problem or barrier in the long run,
when you run into problems that can not be achieved with them.

Today each site uses its own Design System that is just made for the task
at hand. This might give us a little more work at the beginning, but will
provide us with full liberty in the future. We will follow this route.

4members will use Sass in CSS (`.scss`). Hence, globale style options can
simply be changed by tinkering with some global sass variables.
