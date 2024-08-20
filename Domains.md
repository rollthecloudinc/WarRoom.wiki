UPDATE: The enterprise should migrate ALL prod domains to .eco domains. Even consider making .eco a standard for ALL websites including the dev sites. Moving forward any NEW sites MUST be hosted on .eco domains.

UPDATE: (08-20-2024) : All of these domains are to be migrated to base RTC domain: rollthecloud.com

## Authentication

* dev: https://sso.druidcloud.dev
  * dev: https://login-dev.rollthecloud.com
* prod: https://sso.druidcloud.io
  * prod: https://login.rollthecloud.com

The single sign on web experience is managed by AWS Cognito.

ClassifiedsDev is intended to function as a single user pool for all internal and external registrations related to the web products.

Update : (2024-08-20) : We should investigate using Azure or Google instead. One system for all users regardless of employee, contractor, customer, customers user, etc. Azure is just so much more powerful for user management also can take advantage of grant. It makes a lot of sense to use Aure for all user management.

## HEDGE

* dev: https://vertigo.druidcloud.dev
  * https://hedge-dev.rollthecloud.com
* prod: https://vertigo.druidcloud.io
  * https://hedge.rollthecloud.com
* repo: https://github.com/rollthecloudinc/hedge

Vertigo is a back-end work horse, data store of druidcloud. This a monorepo serverless api that contains all the functions to run druids and automate creation. Also provides powerful datastore integrated github as a modern, green database replacement. Vertigo is hosted on aws using lambdas and api gateway.

## Github App

* dev: https://vertigoapp.druidcloud.dev
  * https://climatewarrior-dev.rollthecloud.com
* prod: https://vertigo.druidcloud.app
  * https://climatewarrior.rollthecloud.com
* dev install: https://github.com/apps/rtc-vertigo-dev
* prod install: https://github.com/apps/rtc-vertigo
* repo: https://github.com/rollthecloudinc/vertigoapp
* build repo: https://github.com/rollthecloudinc/vertigoapp-build
* dev objects repo: https://github.com/rollthecloudinc/vertigoapp-objects
* prod objects repo: https://github.com/rollthecloudinc/vertigoapp-objects-prod

Low carbon data storage for JSON, documents, and media files.

## Search

* dev: https://search.druidcloud.dev
* prod: https://search.druidcloud.io

## Spearhead Demo

* dev: https://demo.druidcloud.dev
* prod: https://demo.druidcloud.io
* repo: https://github.com/rollthecloudinc/ipe
* build repo: https://github.com/rollthecloudinc/ipe-build
* dev objects repo: https://github.com/rollthecloudinc/ipe-objects
* prod objects repo: https://github.com/rollthecloudinc/ipe-objects-prod

Online demonstration of druid editor and end to end testing target.

## Spearhead Demo

* dev: https://spearhead.druidcloud.dev
* prod: https://spearhead.druidcloud.io
* repo: https://github.com/rollthecloudinc/spearhead
* build repo: https://github.com/rollthecloudinc/speahead-build
* dev objects repo: https://github.com/rollthecloudinc/spearhead-objects
* prod objects repo: https://github.com/rollthecloudinc/spearhead-objects-prod

Online demonstration of spearhead. This should match up with demo in most cases.

## RollTheCloud

* dev: https://dev.rollthecloud.com (exception to prefix requirement for base domain)
* prod: https://rollthecloud.com
* repo: https://github.com/rollthecloudinc/rtc
* build repo: https://github.com/rollthecloudinc/rtc-build
* dev objects repo: https://github.com/rollthecloudinc/rtc-objects
* prod objects repo: https://github.com/rollthecloudinc/rtc-objects-prod

The nonprofit main site.

## Gambit

* gambit.eco
  * gambit.rollthecloud.com

## Astral

* astral.eco
  * astral.rollthecloud.com

## Zing

* zing.eco
  * zing.rollthecloud.com

# Others

* climateaware.rollthecloud.com
* lovely.rollthecloud.com (canva app)
* silo.rollthecloud.com
* vial.rollthecloud.com
* communitygarden.rollthecloud.com
* craddle.rollthecloud.com
* proximity.rollthecloud.com
* todd.rollthecloud.com