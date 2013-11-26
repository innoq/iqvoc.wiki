Starting with 4.2.0, iQvoc offers federated access to other remote
iQvoc-based endpoints.

In order to search in remote iQvoc instances you need to configure their URIs.
This can be done in instance configuration (/config):

![Screenshot](remote_search_1.png)

**Attention**: Please note that the following features are still WIP and can
only be found in the `master` branch. They have not been released yet.

## Remote Search

Finds concepts in other instances of iQvoc.

The configured endpoints are listed on the search page as additional
sources:

![Screenshot](remote_search_2.png)

Search results on remote instances are listed below local results:

![Screenshot](remote_search_3.png)

## Federated Concept Mappings

Autocompletes concept labels from remote iQvoc servers when assigning concept
mappings.

![Animation](concept-mapper.gif)
