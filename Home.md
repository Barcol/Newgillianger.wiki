Welcome to the Newgillianger wiki!

# Under development:
```
Suggested PR order:

        1. Introduce User model
                |
                V
        2. Upgrade users controller to create users
                |
                V
        3. User authentication
          |                 |
          v                 v
    4. User edit     5. User show/index
          |                 
          v 
    6. User password recovery
                
```
## 1. Introduce User model:
  
### Key Results:
- Introduce User model with basic fields: 
  - email, 
  - password_hash,
  - UUID insted of normal ID

- and its validations:
  - unique, present and valid email
  - present password

- create db migration, with db validations for email and password
- create an User controller with permited params
- migrate
- User model tests
- update readme file

### Acceptance:
User model and migration are consistent with the schema and contain complete validations

## 2. Upgrade users controller to create users
### Key Results:
- add create User controller actions (as json endpoint)
- validate input data (email and password)
- hash password before save to db
- integration specs happy and not-so-happy paths

### Acceptance: 
- user can be created (with valid params)

## 3. User authentication
### Key Results:
- add JWT token gem (or write functionality)
- add POST /login endpoint (generate JWT token from given inpiut email and password)
- verify password during login
- test login and authorization

### Acceptance:
- user can log in

## 4. User edit
### Key Results:
- add update endpoint to Users controller
- only authorized user can edit own data (only email for now)
- test authorized and non-authorized user email edit

### Acceptance
- user can edit only own email (no need for admin to change this)

## 5. User show/index
### Key results:
- add show and index User endpoints (do not return password hash in any case)
- tests

### Acceptance
- there is possibility to list all users and show particular User via its ID

## 6. User password recovery
### Key results:
- add endpoint to generate recovery token
- add endpoint to create a new password, when proper token is provided
- user can edit only its own password
- tests

### Acceptance
- only user with proper token can edit its own password
