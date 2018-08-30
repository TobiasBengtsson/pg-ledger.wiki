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

## Commodities

A **commodity** most often represents a particular currency, although you are of course free to use it for anything suitable (for example ounces of gold). We'll just define one commodity here - US Dollars. Should be easy enough:

`SELECT public.add_commodity('USD');`

To see all commodities in the system (you should only have one at this point):

`SELECT * FROM public.commodity;`

You'll see a commidity with the name "USD", but also two additional fields: _is_prefix_ and _has_space_. They have no significance for pg-ledger itself, but indicates to external programs that might generate printed text how to print the commodity in relation to the amount. The default is including space and writing the commodity after the amount like this: "123.45 USD". If you want for example "$123.45" instead you can override the default: `SELECT public.add_commodity('$', true, false);`

## Transactions

Now that we have some accounts and a commodity we can finally start to enter our transactions into the system. The first transaction you probably want to enter is a bit special, because it sets the _initial balances_ of the accounts.

Let's say you have 100,000 USD on your savings account, 1,000 USD on your current account and a house mortgage of 80,000 USD. However, if we try to enter those initial balances straight away:

```
SELECT public.add_transaction(
	'2018-08-30',
	'Initial Balances',
	ROW('Assets:Bank:Current', 1000, 'USD'),
	ROW('Assets:Bank:Savings', 100000, 'USD'),
	ROW('Liabilities:Bank:Mortgages', -80000, 'USD')
);
```

we run into an error:

`ERROR: Sum of transaction row amounts are distinct from zero.`

The reason is that the transaction must **balance** -- for every commodity contained in the transaction, the sum of all rows of that commodity needs to be exactly zero.

We get around this "problem" by also adding an Equity account. This account in principle represents the difference between Assets and Liabilities, i.e. your net wealth. A negative (credit) amount on this account means that you have positive net wealth and vice versa. Read up on double-entry accounting for a more in-depth explanation.

`SELECT public.add_account('Equity');`

Now let's retry adding the transaction, but now also including the Equity balance:

```
SELECT public.add_transaction(
	'2018-08-30',
	'Initial Balances',
	ROW('Assets:Bank:Current', 1000, 'USD'),
	ROW('Assets:Bank:Savings', 100000, 'USD'),
	ROW('Liabilities:Bank:Mortgages', -80000, 'USD'),
	ROW('Equity', -21000, 'USD')
);
```

Success! Also note that this function returns an UUID -- this is the transaction ID of the newly saved transaction.