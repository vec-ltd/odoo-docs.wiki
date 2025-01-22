# Website Snippets

In order to build a website page, you can drag-and-drop different "snippets".  Odoo comes with many, many snippets OOTB that can cover 90% of what you want to do (like Odoo usually does).  Being able to complete that last 10% is where the development work begins!

## Snippet Template

The basic building block of a snippet is the template.  It typically looks something like this.  Let's call our example snippet "Gumbo"

```xml
<template id="gumbo_template_id" name="Gumbo">
    <section class="gumbo_selector">
        <div class="container">
            <!-- Snippet content goes here -->
            <div class="row">
               <h3>Gumbo is Tasty</h3>
            </div>
        </div>
    </section>
</template>
```

## Odoo Snippets Menu

Odoo has a template with ID website.snippets.  By default, this contains all the existing Odoo Snippets that come OOTB.  It appears on the right hand side when you click "Edit" on the web page you are building:

<img width="288" alt="image" src="https://github.com/user-attachments/assets/f8bea9e1-e426-437e-b538-80d39b33b566" />

By extending this template, it is possible to add links to snippets, such that when you drag and drop them, your snippet template is rendered onto the screen.  This is how these new snippets could be added to this menu item as shown in the orange rectangle.

You do this like extending any Odoo template:

```xml
<template id="gumbo_location" inherit_id="website.snippets" priority="8">
    <xpath expr="//div[@id='snippet_effect']//t[@t-snippet][last()]"  position="after">
        <t 
            t-snippet="my_module.gumbo_template_id" 
            t-thumbnail="/my_module/static/img/gumbo.png"
        />
    </xpath>
</template>
```

You can use the special t-snippet call to pass in your snippet template ID, and Odoo takes care of the rest.  There are other options you can pass in such as a thumbnail image (can be png, svg etc).

## Snippet Options

Once this snippet is dragged onto the page, an options menu will appear if you click the snippet on the page.  Each snippet comes with some default options, which you can also extend.

The way Odoo chooses which snippet option components to render for your snippet, is based on a CSS selector.  Note how my snippet had the class "gumbo_selector".  I can force Odoo to render additional snippet options by tagging them with that CSS selector.  Odoo will parse the currently selected snippet, then look for snippet options that match on the CSS selector pattern you provide.

Example:

```xml
<template id="gumbo_options_id" inherit_id="website.snippet_options">
    <xpath expr="." position="inside">
        <div data-selector=".gumbo_selector" string="Options Title">
            <we-row string="Form Label">
                <we-button >Button Label</we-button>
            </we-row>
        </div
    </xpath>
</template>
```

