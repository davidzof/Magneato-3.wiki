Permissions on pages and attachments (files) use the CRUD (Create, Read, Update and Delete) model. Permissions are stored as part of a page metadata as a 16 bit, bitmap representing the four classes of user: Super Users, Owners, Groups and Everyone. A page has a single owner (the page creator) and can belong to zero or more groups. Generally the group is inherited from the parent page, or if there is no parent, the default group. A user can also be a member of one or more groups, typically the default group.

For example:

`sup |own |grp |evry`
`crud|crud|crud|crud`
`1111|1111|1100|0100`

In this example Super Users (these can be users such as Administrators or Moderators) can perform any task on a page as can the owner of the page (the person who created the page first). Members of the pages group(s) can create (that is, create child pages and read the page. Everyone else has read permissions.

## Super Users

## Page Attachments / Files

## Read Permissions and Caching

In general, for public websites, read permissions are turned off (this is done in the config.yml file) as they prevent page caching so have an impact on performance.
