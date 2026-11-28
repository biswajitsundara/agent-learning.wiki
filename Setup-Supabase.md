## 1. What is Supabase?

Supabase is an open-source Backend-as-a-Service platform built around
PostgreSQL. It provides:

-   **PostgreSQL database** --- store and query application data.
-   **Authentication** --- email/password, magic links, social login,
    and more.
-   **Storage** --- store files such as images and documents.
-   **Auto-generated APIs** --- access database tables through APIs and
    client libraries.
-   **Realtime** --- receive database changes in supported use cases.
-   **Edge Functions** --- run server-side TypeScript functions.

You can use Supabase as the backend for React, Next.js, mobile, and
other applications.

## 2. Create a Supabase account

1.  Open the [Supabase website](https://supabase.com/).
2.  Select **Start your project** or open the [Supabase
    Dashboard](https://supabase.com/dashboard).
3.  Sign up using one of the sign-up options shown (for example, GitHub
    or email).
4.  Complete any email verification or authentication step.
5.  Sign in and open the Dashboard.

You may be asked to create or select an **organization**. An
organization is a workspace that groups your Supabase projects.

## 3. Create an organization (if prompted)

1.  Choose **New organization**.
2.  Enter an organization name, such as `My Learning Projects`.
3.  Select the plan offered for the organization.
4.  Complete the creation flow.

For personal learning, start with the available Free plan and review its
current limits before using it for anything important.

## 4. Create your first Supabase project

A Supabase project includes a managed PostgreSQL database and the
Supabase services associated with it.

1.  In the Dashboard, select **New project**.
2.  Select the organization in which the project should live.
3.  Enter a project name, for example `supabase-learning`.
4.  Create a strong database password.
    -   Use a password manager to generate and store it.
    -   Do not commit it to Git or paste it into frontend code.
    -   This is the PostgreSQL database password, not your Supabase
        account password.
5.  Select a region close to your users and application servers. For
    users in India, choose an available nearby region (for example,
    Mumbai if it is offered).
6.  Choose the plan/compute options available to you.
7.  Select **Create new project**.

Project provisioning can take a few minutes. Wait until the project is
ready before continuing.



## 5. Database connection string (backend use)

If a trusted backend needs a native PostgreSQL connection, open
**Connect** in the project Dashboard and select the appropriate
connection method.

Use the connection option that matches your deployment:

-   **Direct connection:** suitable for persistent services when the
    network supports it.
-   **Session pooler:** useful for clients that need IPv4 compatibility
    or session-level connections.
-   **Transaction pooler:** often useful for serverless or short-lived
    connections; check its feature limitations.

Copy the connection string from the Dashboard rather than constructing
the hostname yourself. Replace the password placeholder securely. Store
the full connection string in a server-side secret manager or private
environment variable.

A frontend React application generally does not need a PostgreSQL
connection string. Use the Project URL, Publishable key, Supabase client
library, and RLS instead.



