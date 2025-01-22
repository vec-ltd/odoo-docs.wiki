# Odoo Endpoints

Odoo has 3 main user types, and 3 main endpoints that serve them.

Note that any Odoo web session ALWAYS has a user from the database.  Always.  If you are not authenticated, you get assigned the ID of the "public" user.  If you login, you get your own ID.  

Each user that logs in is either a "portal" user, in which case they get access to the portal app which is hosted at the "/my" endpoint.  Or you are an "internal" user, in which case you get access to the Odoo web client, which is hosted at "/web".

