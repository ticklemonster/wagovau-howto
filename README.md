# WA.gov.au design using Salesforce Build Your Own (LWR) Site

This provides an example site that shows how to configure a Salesforce Experience Cloud site to follow the wa.gov.au style guidelines.

Author: mclements@salesforce.com
State: work in progress...


## How to Deploy

1. Create a scratch or sandbox org to try this out.  The default scratch org setup for this project should work fine.

2. Create a **Build Your Own (LWR)** Enhanced site called "demo". You can create the new site manually through the UI or using the following CLI:

    `sf community create --name demo --template-name 'Build Your Own (LWR)' --url-path-prefix demo templateParams.AuthenticationType=AUTHENTICATED_WITH_PUBLIC_ACCESS_ENABLED`

3. Deploy this project

4. Review the site 