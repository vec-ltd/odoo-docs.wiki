## Odoo Core

The main thing to understand about Odoo, is this; at its core, it is basically a web framework.  The backend is written in Python and uses Postgresql, and the frontend is an SPA written in their own JS framework called Owl.

So when you open up Odoo, the backend is serving up an Owl SPA, which then interacts with the Python backend to perform operations, read data etc.

Almost everything is configured using XML, from the backend configuration, to the frontend templates.  Whereas in ReactJS you might use JSX templates, in Odoo OWL uses XML templates.

The reason for this, is XML is highly extensible.  You can define an XML object in multiple places and as long as it matches on the ID, you can essentially 'patch' the same object later on.  This is a crucial aspect of how development in Odoo works.

As an example, let's suppose we define an instance of MyObject with id 123:

```xml
<MyObject id="123">
  <field name="comment" />
</MyObject>
```

Later on, in a completely different part of the project, we could define something like this:

```xml
<MyObject id="123">
  <field name="image" />
</MyObject>
```

And Xml has the capability to then merge these two documents, so in effect, MyObject with id 123 will actually have 2 fields.