# Roles and permissions

RDMO uses two independent role systems:

* **Project roles** (`Owner`, `Manager`, `Author`, `Guest`) are assigned per project and control what a user can do inside that project.
* **Site roles** (`Member`, `Manager`, `Editor`, `Reviewer`) are assigned per site and control instance-wide access, i.e. the projects of the site and the management interface.

On top of that, `Superuser` accounts bypass all permission checks. The two systems are combined: a user can be a `Guest` in one project, an `Owner` in another, and a site `Editor` at the same time.

## Project roles

Every membership of a project has exactly one role. If you create a project, you become its `Owner` automatically. Projects created by an import or through the API are handled the same way.

* **Owner**: all permissions, including managing the members and deleting the project. In the web interface, the last owner of a project cannot be removed or demoted, and cannot leave the project, so that a project always has an owner.
* **Manager**: everything except managing members and deleting the project. Managers can change the project settings, create snapshots, and export and import the project.
* **Author**: can read the project and answer questions, i.e. add, change and delete values, change the progress and change issues.
* **Guest**: read-only access to the project, including its values and snapshots.

A **site manager** of the site the project belongs to has the same permissions as an owner in all projects of that site, even without being a member (see [Site roles](#site-roles)).

### Assigning project roles

Members are managed in the **Members** panel on the project page:

1. Owners and site managers click the plus icon next to **Members** and enter the username or e-mail address of the user.
2. A role is selected (`Author` is preselected) and the member is invited.
3. If `PROJECT_SEND_INVITE` is enabled (the default), RDMO sends an e-mail with a link that adds the user to the project with the assigned role. The link becomes invalid after `PROJECT_INVITE_TIMEOUT` seconds; by default it does not expire.
4. Site managers (and superusers) can use **Add member silently** to add an existing user directly, without sending an e-mail.

The role of an existing member can be changed with the pencil icon, and members can be removed. Only owners and site managers can do this. A membership can also be changed through the API, where the same permissions apply (see [API](../administration/api)).

Users can leave a project themselves, as long as they are not its last owner.

These checks for the last owner are implemented in the web interface. The API does not prevent removing or demoting the last owner of a project, so scripts that change memberships should take care to leave at least one owner in each project.

### Role inheritance in nested projects

RDMO supports nested projects (see [Nested projects](../configuration/projects.md#nested-projects)). Role checks are evaluated for the project and then for its parent projects: an owner, manager, author or guest of a parent project has the same role in all of its subprojects, without an extra membership. The reverse is not true — a member of a subproject has no access to the parent project.

### Visible projects

Independently of memberships, a site manager can make a project visible to all users of selected sites (with `MULTISITE = True`) or of selected groups (with `GROUPS = True`), for example to provide a template project. Visible projects can be read by these users without being a member. The feature can be disabled with `PROJECT_VISIBILITY = False`; see [Visible projects](../configuration/projects.md#visible-projects).

### Restricting project creation

By default, every user can create projects. With `PROJECT_CREATE_RESTRICTED = True`, only users in the groups listed in `PROJECT_CREATE_GROUPS` are allowed to create new projects; see [Restrict project creation](../configuration/projects.md#restrict-project-creation).

## Site roles

Site roles are stored in a `Role` object, one per user, which references sites for each role. When a user account is created, the user is added as a `Member` of the current site automatically. The other site roles are assigned by an administrator.

* **Member**: Membership of the site. By itself, this role grants no additional permissions; it is used to associate users with a site in a multisite setup. |

* **Manager**: Site manager. Has access to all projects of the site, with the permissions of a project owner, including managing members, publishing projects as visible projects, and adding members silently. Does not grant access to the management interface.

* **Editor**: Can access the [management interface](index) and create, change and delete all content (catalogs, questions, attributes, options, conditions, tasks, views) of their sites. Can upload and import content.

* **Reviewer**: Can access the management interface and view all content of their sites, but cannot change anything. Upload and import are not allowed. This role is useful for demonstration or review purposes.

In a multisite setup, the rights of editors and reviewers are evaluated per content element: if the **Editors** field of an element contains sites, only editors of these sites can change it and only reviewers of these sites can review it. If the field is empty, all editors and reviewers of the instance can access the element. Whether a user may open the management interface at all is decided by the current site.

### Assigning site roles

Site roles are assigned in the admin interface under **ACCOUNTS** → **Roles**:

1. Open **Roles** under **ACCOUNTS**.
2. Select the user (the list can be searched by username or e-mail and filtered by role).
3. Move the sites for which the user should have the role to the **Member**, **Manager**, **Editor** or **Reviewer** field.
4. Save the role.

The admin interface shows the roles of a user, but they cannot be changed from the user-facing pages. Changing them requires staff status and the corresponding model permissions for the `Role` model; superusers can always change them.

## Superusers

Superusers pass every permission check. They can access the admin interface, the management interface, and the projects and values of all users. To make a user a superuser, tick **Superuser status** in the user's entry under **AUTHENTICATION AND AUTHORIZATION** → **Users**; see [Users and Groups](../administration/users).

## Related settings

* `PROJECT_SEND_INVITE`, `PROJECT_INVITE_TIMEOUT` — see [Invite users to projects](../configuration/email.md#invite-users-to-projects)
* `PROJECT_CREATE_RESTRICTED`, `PROJECT_CREATE_GROUPS` — see [Restrict project creation](../configuration/projects.md#restrict-project-creation)
* `PROJECT_VISIBILITY` — see [Visible projects](../configuration/projects.md#visible-projects)
* `MULTISITE`, `GROUPS` — see [Multisite](../configuration/multisite.md)
