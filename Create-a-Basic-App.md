This guide will give you the basic steps of how to create an App, which is a process I found very confusing the first time I did it.

I will basically follow the Official Docs in this, but supplement it with the information that I feel is really lacking from the Official Docs.

## Scaffolding

To be honest, the Official Docs do a pretty decent job of explaining how to setup a development environment, so I won't bother expanding on that much here.

Personally I used docker-compose to setup Odoo, so I will include that file here:

```yaml
version: '3.1'

services:
  odoo:
    image: odoo:16.0
    platform: linux/amd64
    depends_on:
      - odoo_db
    ports:
      - "8069:8069"
    environment:
      - HOST=odoo_db
      - USER=odoo
      - PASSWORD=myodoo
    # volumes:
    #  - ./custom-modules/my_basic_app:/mnt/extra-addons/my_basic_app
    # command: odoo --addons-path=/mnt/extra-addons -u my_basic_app

  odoo_db:
    image: postgres:14
    platform: linux/amd64
    environment:
      - POSTGRES_DB=postgres
      - POSTGRES_PASSWORD=myodoo
      - POSTGRES_USER=odoo
    volumes:
      - ./.docker-data/postgresql:/var/lib/postgresql/data
```

The most important thing to note, is your module must conform to a specific folder structure, and that it must be inside the /mnt/extra-addons folder.

To begin with, I'd run the containers first so you have an environment from which you can scaffold the new module.  Jump into the container with 'docker-compose exec odoo bash' and run this command:

```bash
odoo scaffold my_basic_app /mnt/extra-addons
```

You can then copy these files to your host machine like so:

```bash
docker-compose cp odoo:/mnt/extra-addons/my_basic_app ./custom-modules/my_basic_app
```

From then on, if you uncomment the command line and the volume mounts in the docker-compose file, every time you boot Odoo it will refresh your module, which is quite useful.

You can then edit the scaffolded module to meet your requirements

## Module Components

There are some points that I felt were not well explained in the Official Docs.

In the data field in the manifest file, you can add in as many xml files as you like.  This allows you to split out the various types of module configuration into multiple files if you want to.

### Menus

I personally like to add a menus.xml file, and put all my menu configuration in there.  These configuration options will control the menus as they appear in the top-left of your module.  For example, the Odoo ships a module called "Project".  It has a menu that looks like this:

<img width="478" alt="image" src="https://github.com/vec-ltd/odoo-docs/assets/125917428/9eadb1ac-c538-4ae4-997f-e24bf727bb8a">

There are a couple of rules to know here.

1. If you define a menu with no 'parent' attribute, then it will essentially be the root menu in your system.  So it will appear as the left-most menu, and will be the most senior menu in your module.

Example:

```xml
<menuitem name="Project" id="unique_id" />
```

2. If you create a menu item whose parent is the root menu item, then it will appear in the top bar as in the image.  Examples like "My Tasks" or "Reporting".  You would do it like this:

```xml
<menuitem name="Reporting" id="another_unique_id" parent="unique_id" />
```

3. If you create a menu item whose parent is one of the things I mentioned above (i.e. one down from the root menu), then it will appear as a drop-down option if you click on that menu.  Like so:

<img width="478" alt="image" src="https://github.com/vec-ltd/odoo-docs/assets/125917428/dbd1647f-f3aa-4bfd-b9ab-20cf838d6198">

So you get 3 levels of menu items.  The root, then the main ones along the top, then the drop-down options from the main ones along the top.


