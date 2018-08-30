# Installation

Make sure you have PostgreSQL 9.1 or newer installed on a machine of your choice.

You will also need to be able to install the [uuid-ossp](https://www.postgresql.org/docs/devel/static/uuid-ossp.html) extension (the installation of uuid-ossp is a part of the installation script).

Now, create a new database with any name you want.

Run the contents of the file `src/db.pgsql` within the context of your new database.

If the installation was successful, you should see no error message.

# A Gentle Introduction

This section introduces you to the basic concepts of pg-ledger; you can find a more detailed documentation of those in other pages of this Wiki. You are assumed to have a basic understanding of double-entry accounting.

First of all, you are only supposed to use the functions and views defined under the **public** schema to interact with the application (both as a human and as another computer program).

Before we can start to record any **transaction**s we need to define at least one **account** and one **commodity**. 

## Accounts

Execute the following to create your first account(s):

`SELECT public.add_account('Assets:Bank:Current');`

If you are familiar with ledger-cli, you will recognize the colon (:) character as the delimiter between parent and sub-accounts. The account path "Assets:Bank:Current" represents the account _Current_ which is a sub-account of _Bank_ which in turn is also a sub-account of _Assets_ which in turn is a top-level account. When you run the command above, pg-ledger actually creates all three accounts at once and places them in the correct hierarchical structure.

You also have a savings account at your bank, so let's also create an account for that one:

`SELECT public.add_account('Assets:Bank:Savings');`

This time only one new account is created, since both the top-level Assets account and the sub-account Bank already existed in the database (you can always see what accounts are in the database by `SELECT * FROM public.account;`).

Now it's time to add an account for your house mortgage:

`SELECT public.add_account('Liabilities:Bank:Mortgages');`

This time, three new accounts are created. The reason is that the account _Assets:Bank_ is semantically different from _Liabilities:Bank_. Had you instead opted for the opposite order (_Bank:Assets_ and _Bank:Liabilities_), only one top-level _Bank_ account would have been created. The choice is yours; you can always keep track of Assets and Liabilities using **formulas** if you opt for the second approach (more on formulas later).