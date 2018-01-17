When you [bootstrap] Bridge for the first time, it will create a test study, but no accounts. This guide goes over creating the initial admin account, as well as creating other accounts (dev, researcher, worker, consented users).

# Creating the initial admin account

1. Using an HTTP tool such as [Postman](https://www.getpostman.com/), make a `POST /v3/auth/signUp` to Bridge server:

        {
          "study":"api",
          "email":"bridge-admin@example.com",
          "password":"n0t_a_r3al_p@ssword"
        }

    Substituting bridge-admin@example.com with your email address, of course.

2. This will send a verification email to the given email address. Check that email and click the link to verify the account.
3. Unfortunately, in order to grant admin privileges, you have to already have admin privileges. Fortunately, you can always grant admin privileges through the database. Connect to the database and run the query `select id from Accounts where studyId='api' and email='bridge-admin@example.com'` (again, substituting your email address).
4. Run the query `insert into AccountRoles (accountId, role) values ('1a6WYXGWXByTb8tsSXS8l1', 'ADMIN')`, substituting the account ID from the previous step.

Your account now has admin privileges. And now that you have admin privileges, you can create more admin accounts using the steps in the next session.

Note: Most admin account APIs are global. As such, you generally don't need to make admin accounts for each study, and you definitely should not create an admin account on a production server for anyone outside of Sage.

Note: See https://sagebionetworks.jira.com/browse/BRIDGE-1999 for long-term plans to bootstrap the initial admin user without requiring direct DB access.

# Creating privileged accounts

1. Using an HTTP tool such as [Postman](https://www.getpostman.com/), sign in to your Bridge Server with your admin account. This can be done using `POST /v3/auth/signIn`:

        {
          "study":"api",
          "email":"bridge-admin@example.com",
          "password":"n0t_a_r3al_p@ssword"
        }

    Note that this looks identical to the signUp request.

2. Then make the following request as a `POST /v3/users`:

        {
          "study":"api",
          "email":"other-account@example.com",
          "roles":["DEVELOPER"]
        }

    again, substituting other-account@example.com with a real email address.

    Valid roles are ADMIN, DEVELOPER, RESEARCHER, TEST_USERS (note the plural), or WORKER.
3. Due to a bug that will be fixed in https://github.com/Sage-Bionetworks/BridgePF/pull/1626, this user's email address is not yet verified. To verify the email address, send a request to Bridge using `POST /v3/auth/resendEmailVerification`:

        {
          "study":"api",
          "email":"other-account@example.com"
        }

    _WARNING:_ This creates the user as already verified. Don't use this method to create accounts for fake email addresses. Doing so will cause emails (consent, password reset, etc) to bounce, and this will hurt our rating with SES and make it harder to send emails in the future.
4. This creates the user, but they will have no password. After the email address is verified, you will need to send a password reset request. This can be done by making a request to Bridge using `POST /v3/auth/requestResetPassword`:

        {
          "study":"api",
          "email":"other-account@example.com"
        }

    Once that user receives that email and resets their password, they will be able to sign in and use their account.

Note: Create User can currently only create accounts in the same study as the admin. The only known workaround is to signUp in the other study and edit the database directly. See https://sagebionetworks.jira.com/browse/BRIDGE-2085

# Creating Consented Participants

TODO