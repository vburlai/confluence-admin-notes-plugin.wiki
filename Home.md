# About

Created during several week-ends by Vitaly Burlai for Atlassian Codegeist Hackaton 2015.

Confluence Admin Notes provides Confluence administrators with an ability to put notes right in Confluence Administration area.

Its goals are:
* to improve collaboration between Confluence administrators
* to ease maintenance
* to simplify deployment

# Installing

You can find 'Confluence Admin Notes' in Atlassian Marketplace.
Go to 'Administration' -> 'Add-ons' -> 'Find add-ons' and use search.

# Using

Once installed you are now able to add your notes in Confluence Administration area.
Adding notes to plugins is currently implemented.

# Adding notes to plugins

Go to 'Administration' -> 'Add-ons' -> 'Manage add-ons'.
You will notice Confluence Admin Notes icon at the right side.
![Confluence Admin Notes drop-down](https://raw.githubusercontent.com/vburlai/confluence-admin-notes-plugin/master/src/main/resources/images/screenshot1.jpg)

It shows you notes there where created.
To add notes you may want to click the '![Add notes](https://raw.githubusercontent.com/vburlai/confluence-admin-notes-plugin/master/src/main/resources/images/addNotes.png) Add notes' button near the plugin name in 'Manage add-ons' list.

# Administering

All the notes that were added can be found in `Confluence-Admin-Notes-file.json` file in Confluence Home directory. It can be copied from one Confluence instance to another, which may simplify deployment of several instances.
