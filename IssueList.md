## Issue List

The main interface of toucan.
On desktop browsers the interface is split up between a map view and a list/detail view of the issues. On smaller displays either one or the other is shown.

Currently all issues are loaded from the server and then displayed/filtered client side.

The filter options are dynamically generated from the values inside the issues. That means that if there are no e.g. general issues in the issue list this option is not displayed in the filter form/interface.

The map view reacts to the actions in the issues list/detail view. It tries to pan the map to selected issues and sometimes zooms the map to accomodate all issues displayed in the list view. *This behaviour is currently not specified and might lead to weird results*
