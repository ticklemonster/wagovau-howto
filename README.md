# WA.gov.au design using Salesforce Build Your Own (LWR) Site

This provides an example site that shows how to configure a Salesforce Experience Cloud site to follow the wa.gov.au style guidelines.

Author: mclements@salesforce.com
State: work in progress...


## How to Deploy

1. Create a scratch or sandbox org to try this out.  The default scratch org setup for this project should work fine.

2. Create a **Build Your Own (LWR)** Enhanced site called "demo". You can create the new site manually through the UI or using the following CLI:

    `sf community create --name demo --template-name 'Build Your Own (LWR)' --url-path-prefix demo templateParams.AuthenticationType=AUTHENTICATED_WITH_PUBLIC_ACCESS_ENABLED`

3. Install one Salesforce Labs add-ons for LWR Sites:
    - [Personalize Anything for Experience Cloud (LWR)](https://appexchange.salesforce.com/appxListingDetail?listingId=a0N4V00000HKXqnUAH)
    Required: `sf package install --package 04t8X000000xJ5F`

    You could also add some other add-ons, but they are not required.
    - [CMS Content Type Manager](https://appexchange.salesforce.com/appxListingDetail?listingId=a0N3A00000G5spmUAB) used to manage custom CMS data types.
    Optional: `sf package install --package `

    - [Tabs and Accordions for Experience Cloud (LWR)](https://appexchange.salesforce.com/appxListingDetail?listingId=a0N4V00000HEVolUAH)
    Optional. Install with: `sf package install --package 04t8b000000qToq`

    - [Icon for Experience Cloud](https://appexchange.salesforce.com/appxListingDetail?listingId=7c805845-e7de-4a86-96db-c8d9854e0dd2)
    Optional: `sf package install --package 04taj0000003ILN`

    - [Flexi-Grid Layout for Experience Cloud (LWR)](https://appexchange.salesforce.com/appxListingDetail?listingId=a0N4V00000Gv1psUAB)
    Optional: `sf package install --package 04tDn000000Rxh5`

    - [Linkify Anything for Experience Cloud (LWR)](https://appexchange.salesforce.com/appxListingDetail?listingId=268bc055-1946-48ad-a512-024d1a5b7831)
    Optional: `sf package install --package 04tbm0000003ERR`

    - [Social Sharing for Experience Cloud (Aura/LWR)](https://appexchange.salesforce.com/appxListingDetail?listingId=a0N3A00000FYjsFUAT)
    Optional: `sf package instsall --package 04t6g000008jhiu`

4. Deploy this project

5. Give your user permission to access the Digital Experiences to build your site content.  Do this by finding your user in setup and adding the "DEMO Manage CMS Workspaces" permission set, or using the command line:

    `sf org assign permset --name DEMO_Manage_CMS_Workspaces`

6. Connect the "How To Content" workspace to the "demo" site channel and publish content.

    * Open the **Digital Experiences** App and select the **How To Content** CMS Workspace .

    * From the "Settings" (cog) menu, choose **Channels** and use the **Manage Channels** button to add the *demo* site.

    * From "How To Content" workspace, use **Manage / Import** to import the content from the exports folder in this workspace.
    First import the [1-media-content-*.zip] file, then the [1-content-*.zip] file.
    Select the **Publish all content after import** to publish automatically, then click **Import**.

    You should receive an email once data is loaded.
    You may receive errors on the content load for duplicate items, you can ignore those.

4. Publish the site (from the Builder) and review the result.

## Possible Errors 
If you find some images are not displaying, they may not have been published in the CMS. You can publish them manually - either one-at-a-time, or by creating a collection and publishing that.  

You may find the default Tile Menu shows no icons.  This may require a change to your guest user permissions (the site settings should be correct if you imported this project).

- from the Builder open Settings / General. Find the Guest User Profile *demo Profile* and click on it

- Edit the profile and make sure it has read access to **Documents** object

