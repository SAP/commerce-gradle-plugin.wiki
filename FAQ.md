
## What is the URL I should use for `supportPortalUrl` of the `SupportPortalDownload` task?

Use either the URL that is linked in the hybris Wiki for a given version, or search for hybris commerce Downloads in the SAP Support Portal, click on the version you want to use and use this URL.

1. Go to https://launchpad.support.sap.com/ and login
1. Switch the category to downloads (1) and search for the version (2) (use the search string `hybris <version>` to get the best result)
  [[/images/portal-search.png]]
1. Click on the "Maintenance Software Component" in the results (3) \
   *Make sure to use the "Maintenance Software Component", because only those contain a single download package!*
  [[/images/portal-result.png]]
1. Copy the URL (4). This is the `supportPortalUrl` you have to use for the task.
  [[/images/portal-link.png]]

## Where do I find the `md5Hash` value for a hybris distribution in the SAP Support Portal?

Those can be found in the "Related Info" (1) -> "Content Info" (2), Field "MD5" (3)

[[/images/hash-related.png]]
[[/images/hash-content.png]]