# Inheritance
If changes are needed in an existing module in Odoo we use the inheritance process. Odoo modules should not be updated directly from their files instead we create a custom module and inherit a specific record (views, templates, rules, etc.).

## Model inheritance
To inherit a model, first you need to create a class and then inherit the model inside that class. After you inherit the model you can just add some fields and create functions in that class and it will just point to the inherited model.

```
class OdooClassNameInherit(models.Model):
    _inherit = 'odoo.model.name'

    custom_field = field.Char(string='Some Added field to the odoo.model.name')

    def someFunction(self):
       # Put codes here
       return True
```

## View inheritance
First thing to do is locate the view you want to edit in the Odoo addons folder. Then, you create a custom module and inherit the existing view and do your changes. 

You use the xpath tag to point the specific block you want to change in the Odoo's view then you use the the position parameter (before, after, inside or replace) to adjust where you want to put your custom block.

**Odoo:**
```
<record id="odoo_view_form" model="ir.ui.view">
   <field name="name">odoo.view.form</field>
   <field name="model">odoo.model.name</field>
   <field name="arch" type="xml">
     <form>
       <header>Some Random Header here!</header>
       <sheet>
         <div class="oe_button_box d-flex justify-content-end" name="button_box">
         </div>
       </sheet>
     </form>
   </field>
</record>
```

**Custom module:**

_Position: before_
```
<record id="odoo_view_form_inherit" model="ir.ui.view">
    <field name="name">odoo.view.form.inherit</field>
    <field name="model">odoo.model.name</field>
    <field name="inherit_id" ref="odoo_module.odoo_view_form"/>
    <field name="arch" type="xml">
        <xpath expr="//div[hasclass('oe_button_box')]" position="before">
            <div class="oe_button_box d-flex justify-content-end" name="button_box">
                <button name="button_function"
                        type="object"
                        icon="fa-star">
                </button>
            </div>
        </xpath>
    </field>
</record>
```

_Position: after_
```
<record id="odoo_view_form_inherit" model="ir.ui.view">
    <field name="name">odoo.view.form.inherit</field>
    <field name="model">odoo.model.name</field>
    <field name="inherit_id" ref="odoo_module.odoo_view_form"/>
    <field name="arch" type="xml">
        <xpath expr="//div[hasclass('oe_button_box')]" position="after">
            <div class="oe_button_box d-flex justify-content-end" name="button_box">
                <button name="button_function"
                        type="object"
                        icon="fa-star">
                </button>
            </div>
        </xpath>
    </field>
</record>
```

_Position: inside_
```
<record id="odoo_view_form_inherit" model="ir.ui.view">
    <field name="name">odoo.view.form.inherit</field>
    <field name="model">odoo.model.name</field>
    <field name="inherit_id" ref="odoo_module.odoo_view_form"/>
    <field name="arch" type="xml">
        <xpath expr="//div[hasclass('oe_button_box')]" position="inside">
                <button name="button_function"
                        type="object"
                        icon="fa-star">
                </button>
        </xpath>
    </field>
</record>
```

_Position: replace_
```
<record id="odoo_view_form_inherit" model="ir.ui.view">
    <field name="name">odoo.view.form.inherit</field>
    <field name="model">odoo.model.name</field>
    <field name="inherit_id" ref="odoo_module.odoo_view_form"/>
    <field name="arch" type="xml">
        <xpath expr="//div[hasclass('oe_button_box')]" position="replace">
            <div class="oe_button_box d-flex justify-content-end" name="button_box">
                <button name="button_function"
                        type="object"
                        icon="fa-star">
                </button>
            </div>
        </xpath>
    </field>
</record>
```

## Template inheritance
First thing to do is locate the template you want to edit in the Odoo addons folder. Then, you create a custom module and inherit the existing template and do your changes. 

You use the xpath tag to point the specific block you want to change in the Odoo's template then you use the the position parameter (before, after, inside or replace) to adjust where you want to put your custom block.

**Odoo:**
```
<template id="odoo_template_id" name="Odoo Template Name">
    <t>
      <div class="oe_button_box d-flex justify-content-end" name="button_box">
      </div>
    </t>
</template>
```

**Custom module:**

_Position: before_
```
<template_id="odoo_template_id_inherit name="Odoo Template Name Inherit" inherit_id="odoo_module.odoo_template_id">
  <xpath expr="//div[hasclass('oe_button_box')]" position="before">
    <div class="oe_button_box d-flex justify-content-end" name="button_box">
      <button name="button_function"
                    type="object"
                    icon="fa-star">
      </button>
    </div>
  </xpath>
</template>
```

_Position: after_
```
<template_id="odoo_template_id_inherit name="Odoo Template Name Inherit" inherit_id="odoo_module.odoo_template_id">
  <xpath expr="//div[hasclass('oe_button_box')]" position="after">
    <div class="oe_button_box d-flex justify-content-end" name="button_box">
      <button name="button_function"
                    type="object"
                    icon="fa-star">
      </button>
    </div>
  </xpath>
</template>
```

_Position: inside_
```
<template_id="odoo_template_id_inherit name="Odoo Template Name Inherit" inherit_id="odoo_module.odoo_template_id">
  <xpath expr="//div[hasclass('oe_button_box')]" position="inside">
      <button name="button_function"
                    type="object"
                    icon="fa-star">
      </button>
  </xpath>
</template>
```

_Position: replace_
```
<template_id="odoo_template_id_inherit name="Odoo Template Name Inherit" inherit_id="odoo_module.odoo_template_id">
  <xpath expr="//div[hasclass('oe_button_box')]" position="replace">
    <div class="oe_button_box d-flex justify-content-end" name="button_box">
      <button name="button_function"
                    type="object"
                    icon="fa-star">
      </button>
    </div>
  </xpath>
</template>
```

## Menus inheritance
First thing to do is locate the menu you want to edit in the Odoo addons folder. Then, you create a custom module and inherit the existing menu and do your changes. In this example we will change the menus group access from user to manager. This menu will be accessed only by managers.

Evaluation for groups have numbers representation and each number represents a process.

_There are actually 0-6 numbers for representing each job for a many2many/ one2many field_

_(0, 0, { values }) -- link to a new record that needs to be created with the given values dictionary_

_(1, ID, { values }) -- update the linked record with id = ID (write values on it)_

_(2, ID) -- remove and delete the linked record with id = ID (calls unlink on ID, that will delete the object completely, and the link to it 
as well)_

_(3, ID) -- cut the link to the linked record with id = ID (delete the relationship between the two objects but does not delete the target object itself)_

_(4, ID) -- link to existing record with id = ID (adds a relationship)_

_(5) -- unlink all (like using (3,ID) for all linked records)_

_(6, 0, [IDs]) -- replace the list of linked IDs (like using (5) then (4,ID) for each ID in the list of IDs)_

**Odoo:**
```
<menuitem id="odoo_menu" name="Odoo Menu Name"
    sequence="10"
    web_icon="odoo_module,static/description/random_pic.png"
    groups="odoo_module.group_user"/>
```

**Custom module:**
```
<record id="odoo_module.odoo_menu" model="ir.ui.menu">
    <field name="groups_id" eval="[(6, 0, [ref('odoo_module.group_manager')])]"/>
</record>
```

## Rules inheritance
First thing to do is locate the rule you want to edit in the Odoo addons folder. Then, you create a custom module and inherit the existing rule and do your changes. In this example we will change the rule inside the noupdate=1 data tag, this means that Odoo specifically don't allow editing through inheritance. However, there are cases that it needs to be updated in order to achieve some use cases.

In order to do that we will be calling the write function in the xml and update the noupdate field to False, then we do our changes and revert the noupdate field to True.

In this example we will be changing the domain_force field of the rule so that the users can only see their own records only. domain_force is usually used to set what records are only allowed to a specific user/group, you treat domain_force as some sort of a condition/filter you make to set your desired records in a specific model. 

**noupdate="1"**

**Odoo:**
```
<data noupdate="1">
....
<!-- Other rules goes here --!>
....
        <record id="odoo_user_rule" model="ir.rule">
            <field name="name">Odoo User Rule Name</field>
            <field name="model_id" ref="model_odoo_model_name"/>
            <field name="domain_force">[]</field>
            <field name="groups" eval="[(4, ref('group_user'))]"/>
        </record>
</data>
```

**Custom module:**
```
<!-- Updating the Rule - Start -->
<!-- Function to set the noupdate field to False -->
<function name="write" model="ir.model.data">
    <function name="search" model="ir.model.data">
        <value eval="[('module', '=', 'odoo_module_name'), ('name', '=', 'odoo_user_rule')]"/>
    </function>
    <value eval="{'noupdate': False}"/>
</function>

<!-- Updating the rule's domain_force -->
<record id="odoo_module_name.odoo_user_rule" model="ir.rule">
    <field name="domain_force">[('create_uid', '=', user.id)]</field>
</record>

<!-- Function to set the noupdate field to True again -->
<function name="write" model="ir.model.data">
    <function name="search" model="ir.model.data">
        <value eval="[('module', '=', 'odoo_module_name'), ('name', '=', 'odoo_user_rule')]"/>
    </function>
    <value eval="{'noupdate': True}"/>
</function>
<!-- Helpdesk Ticket User Rule Update - End -->
```

**noupdate="0"/no noupdate tag**

**Odoo:**
```
<data noupdate="0">
....
<!-- Other rules goes here --!>
....
        <record id="odoo_user_rule" model="ir.rule">
            <field name="name">Odoo User Rule Name</field>
            <field name="model_id" ref="model_odoo_model_name"/>
            <field name="domain_force">[]</field>
            <field name="groups" eval="[(4, ref('group_user'))]"/>
        </record>
</data>
```

**Custom module:**
```
<!-- Updating the rule's domain_force -->
<record id="odoo_module_name.odoo_user_rule" model="ir.rule">
    <field name="domain_force">[('create_uid', '=', user.id)]</field>
</record>
```