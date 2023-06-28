## Create or Manage D1 database in clouldflare workers

STEP 1: Login to clouldflare application

STEP 2: Go to home page, Click on D1 > Create database

![image](https://github.com/dheepak-rmn/sample-clouldflare-workers/assets/135533984/8c1d3961-35c6-4ab0-b0af-60cdb3cf3b6a)

![image](https://github.com/dheepak-rmn/sample-clouldflare-workers/assets/135533984/fe6918ba-ae68-4c01-ba49-e826eb7f5710)

_**Note: Database can also be created through wrangler CLI. Ref:https://developers.cloudflare.com/d1/get-started#2-create-a-database**_

STEP 3: Click on the database and create tables by clicking on create table button.

![image](https://github.com/dheepak-rmn/sample-clouldflare-workers/assets/135533984/0c94f6b8-e72a-425c-bd84-3f88255013ff)

STEP 4: Once the database is created. Update the wrangler.toml with the database id

![image](https://github.com/dheepak-rmn/sample-clouldflare-workers/assets/135533984/f5040186-b03e-4811-bad4-247a7fce11be)
https://github.com/dheepak-rmn/sample-clouldflare-workers/blob/65aa59747151a6396f42943ba941a38645567b7c/wrangler.toml#L57