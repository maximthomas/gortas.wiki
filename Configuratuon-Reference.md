**Gortas** can be configured via yaml file

<details><summary><b>Configuration Example</b></summary>

```yaml
authentication:
  realms:
    users:
      modules:
        login:
          type: "login"
          properties:
        registration:
          type: "registration"
          properties:
            primaryField:
              dataStore: "email"
              name: "email"
              prompt: "Email"
            additionalFields:
              - dataStore: "name"
                prompt: "Name"
                name: "name"
      authFlows:
        login:
          modules:
            - id: "login"
              properties:
        registration:
          modules:
            - id: "registration"
              properties:

      userDataStore:
        type: "mongodb"
        properties:
          url:  "mongodb://root:changeme@localhost:27017"
          database:   "users"
          collection: "users"
          userAttributes:
            - "name"
            - "email"

session:
  type: "stateful" #could be also stateful
  expires: 60000
  dataStore:
    type: "mongo"
    properties:
      url: "mongodb://root:changeme@localhost:27017"
      database:   "session"
      collection: "sessions"

server:
  cors:
    allowedOrigins:
      - http://localhost:3000
```
</details>

There are some important sections:

* `authentication` - contains realms comfigurations. Realm - basically is a user storage, for example, users, staff, clients etc.
  * `modules` - authentication module collection
  * `authFlows` - defines authentication flow, should contain one or more modules
  * `userDataStore` - user data store settings
* `session` - defines session settings
  * `type` - session type, could be `stateful` and `stateless`
  * `espires` - `session lifetime in milliseconds`
  * `dataStore` - session datastore settings
* `server` - server settings, defines  CORS policy

