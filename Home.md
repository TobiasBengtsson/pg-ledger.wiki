**pg-ledger** is a double-entry accounting database, similar but not equal to [ledger-cli](https://www.ledger-cli.org/). The main difference is that in pg-ledger you have your data stored in a relational database instead of a plain text file, which makes it a bit easier to integrate with other software (potentially over a computer network).

There are also some differences in concepts, especially when it comes to the handling of commodities which is done with less magic in pg-ledger compared to ledger-cli (there is no automatic conversion).

**pg-ledger** is not really meant to be used directly by humans, but rather act as a versatile and powerful component in a larger architecture. I'm currently working on an API and a web front-end that will use pg-ledger as database. However if you want to develop a CLI or a GUI on top of pg-ledger, feel free! Please keep in mind that pg-ledger is licensed 
according to the GNU Affero General Public License version 3.

If you are new to pg-ledger, visit Getting Started.
