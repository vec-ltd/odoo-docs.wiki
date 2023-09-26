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

