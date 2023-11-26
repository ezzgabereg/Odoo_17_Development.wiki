# **Packaged installers**

### Prepare <br>
**Odoo needs a [PostgreSQL](https://www.postgresql.org/) server to run properly.**
The default configuration for the Odoo ‘deb’ package is to use the PostgreSQL server on the same host as the Odoo instance. Execute the following command to install the PostgreSQL server:
` sudo apt install postgresql -y`
----------------------------------------------------
### Repository <br>
**Odoo S.A. provides a repository that can be used to install the Community edition by executing the following commands:**
` wget -q -O - https://nightly.odoo.com/odoo.key | sudo gpg --dearmor -o /usr/share/keyrings/odoo-archive-keyring.gpg`

` echo 'deb [signed-by=/usr/share/keyrings/odoo-archive-keyring.gpg] https://nightly.odoo.com/17.0/nightly/deb/ ./' | sudo tee /etc/apt/sources.list.d/odoo.list`
` sudo apt-get update && sudo apt-get install odoo`
Use the usual apt-get upgrade command to keep the installation up-to-date.
----------------------------------------------------

