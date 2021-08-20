
***
## # Install via Source
This repo is in sfdx format, so the cloning down and using force:source:push (to a scratch) or force:source:deploy to a target org is straightforward:

Cloning:
Cloning:

git clone https://github.com/tsalb/lwc-utils
cd lwc-utils
Deploying:

sfdx force:source:deploy -p utils-core
Optionally, deploy recipes:

sfdx force:source:deploy -p utils-recipes

> git clone https://github.com/manpreet-sfdc/Covid19VaccineNotification.git
> cd Covid19VaccineNotification