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