# Frequently asked questions

## For users

### How can I export my data management plan?

In a project you have two options to export your data management plan.

1. Open the project and select "View answers" from the options menu on the right. You can then export your answers in different file formats.

2. Some catalogs provide specific views that allow you to export the data management plan using a predefined template, for example, to meet the requirements of a funding organization.

### Can I transfer my project to another RDMO instance?

In general, you can export your project as an XML file and import it into another RDMO instance.

However, whether you can continue working with the same catalog depends on the configuration and whether the same or a compatible catalog is available on the target instance.

### Can I change the catalog of an existing project?

Yes. You can change the catalog without losing your answers.

However, not all catalogs are interoperable. Answers associated with questions that are not used in the new catalog will remain stored in the project but will not be displayed in the new interview.

### Can data management plans in RDMO be versioned and cited?

Snapshots capture the state of a project at a particular point in time. You can create a snapshot on the project page.

Plans cannot be published directly from RDMO, but you can export the current state of a project or a snapshot and publish it separately, for example in a repository that assigns persistent identifiers, making the published version citable.

### How can I collaborate with others on a data management plan?

As a project owner, open your project and use the membership functionality to add or invite collaborators. Assign each member a role according to the permissions they need.

See [User role concept in projects](../management/roles.md).

### Where do I start after logging in?

The project overview is your starting point. Create a new project, select a suitable catalog and start answering the questions to develop your data management plan.

### What is a catalog in RDMO?

A catalog is a structured questionnaire that guides you through the preparation of a data management plan. It can address general data management practices or specific requirements of a funder, institution or research discipline.

## For catalog editors and administrators

### Which catalogs are already available?

Catalogs are shared in the [rdmo-catalog repository](https://github.com/rdmorganiser/rdmo-catalog). These can be imported into your RDMO installation and adapted as needed.

### How do I create a new catalog?

With the appropriate editing permissions, you can build a catalog from scratch or copy and adapt an existing one in the management interface.

See the [Guide to develop a catalog in RDMO](../management/catalog-development.md) for step-by-step instructions.

### How do I export a list of all questions in a catalog?

Open the management interface, select the catalog and choose a suitable textual export format from the export options. The available formats depend on the instance configuration.

See [Export and Import](../management/export.md#export).

### What is a view in RDMO?

A view is a template that determines how project answers are presented in an output document. It can select, rearrange and format relevant information independently of the structure of the original questionnaire.

See [Views and their template syntax](../management/views.md).

### Which views are already available?

Existing views are available in the [rdmo-catalog repository](https://github.com/rdmorganiser/rdmo-catalog) and can be imported into your RDMO installation.

### How do I create a new view?

You can create a view in the management interface and define its template using the RDMO view template syntax.

See [Views and their template syntax](../management/views.md) for instructions and examples.

### How does the project role concept work in RDMO?

See [User role concept in projects](../management/roles.md).

### Which user groups are available?

See [Users and Groups](../administration/users.md).

### Does RDMO support multi-tenancy?

Yes. RDMO supports a multisite setup in which several sites share a common database while having their own URLs, themes and configuration. Content availability can be restricted by site. This is not equivalent to fully isolated databases for each tenant.

See [Multisite](../configuration/multisite.md).

### How can I contribute to RDMO?

There are several ways to contribute to RDMO, including software development, creating and maintaining catalogs and views, improving the documentation, reporting bugs and suggesting new features.

If you are interested in contributing, please get in touch with the RDMO association or join our Matrix channel.

For further information, see the [RDMO website](https://rdmorganiser.github.io/).

## Troubleshooting

### I need support. Where can I get help?

You can get in touch with the RDMO association directly or join our Matrix channel to connect with the community.

See the [RDMO website](https://rdmorganiser.github.io/).

### I found a bug. What should I do?

Check the [RDMO issue tracker on GitHub](https://github.com/rdmorganiser/rdmo/issues) to see whether the problem has already been reported. If not, create a new issue describing the problem, the steps to reproduce it, the RDMO version and any relevant error messages. Do not include confidential project data or credentials.
