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

<img width="288" alt="image" src="https://github.com/user-attachments/assets/f5561116-4742-4f0a-8ed0-6ff8b8fdce15" />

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

For a deeper understanding of how these templates are laid out, check out this file from Odoo core:

```
web_editor/static/src/xml/snippets.xml
```

But the point is, if I defined another template like this:

```xml
<template id="gumbo_options_id_2" inherit_id="website.snippet_options">
    <xpath expr="." position="inside">
        <div data-selector=".gumbo_selector" string="Options Title">
            <we-row string="Another Label">
                <we-button >Another Button</we-button>
            </we-row>
        </div
    </xpath>
</template>
```

Then basically when I use the Gumbo snippet, Odoo will merge these two buttons into the snippet options, because both will match on the "gumber_selector" css class.  In other words, EVERY single matching snippet option is loaded, if the snippet template matches on the css selector.

This way you can force your own options to appear for specific OOTB snippets, or even by matching more generic css selectors, you could potentially have it appear in ALL of them.

### Snippet Options Title

The options available can depend on which items you click.  There will always be a "Block" section (see screenshot).  The template that renders this is:

```xml
    <t t-name="web_editor.customize_block_options_section">
        <we-customizeblock-options>
            <we-title>
                <span t-esc="name"/>
                <we-top-button-group>
                    <we-button class="fa fa-fw fa-clone oe_snippet_clone o_we_link o_we_hover_success"
                                title="Duplicate Container"
                                aria-label="Duplicate Container"/>
                    <we-button class="fa fa-fw fa-trash oe_snippet_remove o_we_link o_we_hover_danger"
                                title="Remove Block"
                                aria-label="Remove Block"/>
                </we-top-button-group>
            </we-title>
        </we-customizeblock-options>
    </t>
```

And this is called in this file:

```
web_editor/static/src/js/editor/snippets.editor.js
```

<img width="755" alt="image" src="https://github.com/user-attachments/assets/eff7d32f-9821-4b89-9bc7-e2f24098ab0c" />

Which uses the getName() method defined like so:

```js
    getName: function () {
        if (this.$target.data('name') !== undefined) {
            return this.$target.data('name');
        }
        if (this.$target.is('img')) {
            return _t("Image");
        }
        if (this.$target.is('.fa')) {
            return _t("Icon");
        }
        if (this.$target.is('.media_iframe_video')) {
            return _t("Video");
        }
        if (this.$target.parent('.row').length) {
            return _t("Column");
        }
        if (this.$target.is('#wrapwrap > main')) {
            return _t("Page Options");
        }
        return _t("Block");
    },
```

So it defaults to "Block", but you can also pass in a name argument (as in my example) and it will override that.  Then for specific types of HTML elements it will render either "Image" or "Icon" as the sub heading for that section.