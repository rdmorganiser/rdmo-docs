# Settings

RDMO can be customized using various settings. Since RDMO is based on Django, we use its [built-in settings system](https://docs.djangoproject.com/en/stable/topics/settings/). Almost every setting has a default value, which is set in the RDMO package in [rdmo/core/settings.py](https://github.com/rdmorganiser/rdmo/blob/main/rdmo/core/settings.py).

In the following, the settings that can be changed from their default values to customize your particular RDMO instance are described.

---

## General Settings

### SECRET_KEY

Default: not set

A secret key for this RDMO instance, used for cryptographic signing (e.g. of sessions). It is not set by RDMO and **must** be set in `config/settings/local.py` to a unique, unpredictable value, which needs to be kept secret.

See also: [General settings](general.md) and [SECRET_KEY](https://docs.djangoproject.com/en/stable/ref/settings/#std:setting-SECRET_KEY) in the Django documentation.

### DEBUG

Default: `False`

Debug mode. When enabled, this provides detailed error messages and debugging information, which is useful during development but should never be enabled in production environments due to security risks.

See also: [DEBUG](https://docs.djangoproject.com/en/stable/ref/settings/#std:setting-DEBUG) in the Django documentation.

### ALLOWED_HOSTS

Default: `[]`

List of allowed hosts for this app. If your instance runs under `https://rdmo.example.com`, the list would contain `rdmo.example.com`.

This setting is used for security purposes to prevent HTTP Host header attacks. It should contain the domain names or IP addresses that are allowed to serve your application.

See also: [General settings](general.md) and [ALLOWED_HOSTS](https://docs.djangoproject.com/en/stable/ref/settings/#std:setting-ALLOWED_HOSTS) in the Django documentation.

### INSTALLED_APPS

The list of Django apps for this RDMO instance. By default, it contains the main Django apps, the RDMO apps from the RDMO package and some 3rd party packages. If you use a theme and/or plugins, they can be added to this list, e.g.:

```python
from . import INSTALLED_APPS
INSTALLED_APPS += ['rdmo_theme', 'rdmo_plugin']
```

See also: [INSTALLED_APPS](https://docs.djangoproject.com/en/stable/ref/settings/#std:setting-INSTALLED_APPS) in the Django documentation.

### BASE_URL

Default: `None`

Path prefix used when RDMO runs under an alias, e.g. `BASE_URL = '/rdmo'` for `https://example.com/rdmo`. This setting is prepended to the URL settings (e.g. `LOGIN_URL`, `STATIC_URL`, `MEDIA_URL`) and cookie paths.

See also: [General settings](general.md).

### MULTISITE

Default: `False`

Controls whether the RDMO instance supports multiple sites. When enabled, it allows for different configurations and content for different domains.

See also: [Multisite](multisite.md).

### GROUPS

Default: `False`

If `True`, the visibility of projects can additionally be restricted to particular groups of users (see `PROJECT_VISIBILITY`).

## Authentication Settings

### AUTHENTICATION_BACKENDS

Default:

```python
[
    'rules.permissions.ObjectPermissionBackend',
    'django.contrib.auth.backends.ModelBackend'
]
```

Authentication backends control how users are authenticated. The default configuration includes both the RDMO-specific object permission backend and Django's standard model backend.

### LOGIN_FORM

Default: `True`

Controls whether the login form is displayed on the site.

### PROFILE_UPDATE

Default: `True`

Enables or disables the ability for users to update their profile information.

### PROFILE_DELETE

Default: `True`

Enables or disables the ability for users to delete their profiles.

### ACCOUNT

Default: `False`

Enables or disables local user accounts (via [django-allauth](https://docs.allauth.org)), e.g. login with username and password, password reset and email confirmation.

See also: [django-allauth](authentication/allauth.md).

### ACCOUNT_SIGNUP

Default: `False`

Enables or disables user signup functionality.

### ACCOUNT_GROUPS

Default: `[]`

List of group names. Users are automatically added to these groups when they sign up.

### ACCOUNT_TERMS_OF_USE

Default: `False`

Enables or disables terms of use acceptance during signup.

### ACCOUNT_TERMS_OF_USE_DATE

Default: `None`

Date string (e.g. `'2025-01-01'`) of the latest version of the terms of use. Users who accepted the terms before this date need to accept them again. If `None`, any previous consent stays valid.

### ACCOUNT_TERMS_OF_USE_EXCLUDE_URL_PREFIXES

Default: `('/admin', '/i18n', '/static', '/account')`

URL prefixes that can be accessed without accepting the terms of use.

### ACCOUNT_TERMS_OF_USE_EXCLUDE_URLS

Default: `('/',)`

Exact URL paths that can be accessed without accepting the terms of use.

### ACCOUNT_TERMS_OF_USE_EXCLUDE_URL_CONTAINS

Default: `[]`

List of substrings. URL paths that contain one of them can be accessed without accepting the terms of use.

### ACCOUNT_EMAIL_CONFIRMATION_EXPIRE_DAYS

Default: `7`

Number of days after which email confirmation links expire.

### ACCOUNT_EMAIL_VERIFICATION

Default: `'optional'`

Controls how email verification is handled. Possible values are `'optional'`, `'mandatory'` and `'none'`.

### ACCOUNT_USERNAME_MIN_LENGTH

Default: `4`

Minimum length required for usernames.

### ACCOUNT_PASSWORD_MIN_LENGTH

Default: `4`

Minimum length required for passwords.

### ACCOUNT_ALLOW_USER_TOKEN

Default: `False`

If `True`, users can view their personal API token via the "API token" entry in the account menu and regenerate it there. The token can be used to authenticate against the RDMO API.

### SOCIALACCOUNT

Default: `False`

Enables or disables social account authentication.

See also: [django-allauth](authentication/allauth.md).

### SOCIALACCOUNT_SIGNUP

Default: `False`

Enables or disables signup via social accounts.

### SOCIALACCOUNT_GROUPS

Default: `[]`

Defines groups that users are automatically added to when they sign up via a social account. The setting is a dictionary that maps the provider ID to a list of group names, e.g.:

```python
SOCIALACCOUNT_GROUPS = {
    'orcid': ['orcid_users'],
}
```

### SOCIALACCOUNT_AUTO_SIGNUP

Default: `False`

Setting of django-allauth. If `True`, users signing up via a social account skip the signup form when all required information is provided by the identity provider. RDMO changes the default of django-allauth from `True` to `False`.

See also: [SOCIALACCOUNT_AUTO_SIGNUP](https://docs.allauth.org/en/latest/socialaccount/configuration.html) in the django-allauth documentation.

## Shibboleth Settings

### SHIBBOLETH

Default: `False`

Enables or disables Shibboleth authentication.

See also: [Shibboleth](authentication/shibboleth.md).

### SHIBBOLETH_LOGIN_URL

Default: `'/Shibboleth.sso/Login'`

URL to the Shibboleth login endpoint.

### SHIBBOLETH_LOGOUT_URL

Default: `'/Shibboleth.sso/Logout'`

URL to the Shibboleth logout endpoint.

### SHIBBOLETH_USERNAME_PATTERN

Default: `None`

Regular expression that is matched against the username on logout. Only users whose username matches are also logged out from Shibboleth (redirected to `SHIBBOLETH_LOGOUT_URL`). If `None`, all users are logged out from Shibboleth.

## Internationalization Settings

### LANGUAGE_CODE

Default: `'en-us'`

The default language code for the application.

### TIME_ZONE

Default: `'Europe/Berlin'`

The default time zone for the application.

### LANGUAGES

Default:

```python
(
    ('en', _('English')),
    ('de', _('German')),
)
```

List of supported languages for the application. RDMO supports up to 5 languages. The order matters, since the content (e.g. questions and help texts) is stored in one field per language (`lang1` to `lang5`) in the same order. For this reason, it is recommended to configure this setting before any content is imported or created.

See also: [General settings](general.md).

## Database Settings

### DATABASES

Default:

```python
{
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': 'db.sqlite3'
    }
}
```

Database configuration. The default uses SQLite, which works well for development. For production, we recommend PostgreSQL or MySQL.

See also: [Databases](databases.md).

## Email Settings

### EMAIL_BACKEND

Default: `'django.core.mail.backends.console.EmailBackend'`

Email backend to use for sending emails. In production, you will usually want to configure a real email service.

See also: [E-Mail](email.md).

### DEFAULT_FROM_EMAIL

Default: `'info@example.com'`

Default email address to use for sending emails.

### EMAIL_RECIPIENTS_CHOICES

Default: `[]`

List of `(email, label)` tuples, which are offered as recipients when an issue is sent by email, e.g.:

```python
EMAIL_RECIPIENTS_CHOICES = [
    ('support@example.com', 'Support team'),
]
```

### EMAIL_RECIPIENTS_INPUT

Default: `False`

If `True`, users can enter their own email recipients (one per line) when an issue is sent by email. If `EMAIL_RECIPIENTS_CHOICES` is also set, users can choose from those recipients, enter their own, or both.

## Project Settings

### OVERLAYS

Default:

```python
{
    'projects': [
        'projects-table',
        'create-project',
        'import-project',
        'support-info'
    ],
    'project': [
        'project-questions',
        'project-catalog',
        'project-issues',
        'project-views',
        'project-memberships',
        'project-snapshots',
        'export-project',
        'import-project',
        'support-info'
    ],
    'issue_send': [
        'issue-message',
        'issue-attachments',
        'support-info'
    ]
}
```

Controls which tutorial overlays (the interactive help shown on top of the interface) are available on the different pages.

### EXPORT_FORMATS

Default:

```python
(
    ('pdf', _('PDF')),
    ('rtf', _('Rich Text Format')),
    ('odt', _('Open Office')),
    ('docx', _('Microsoft Office')),
    ('html', _('HTML')),
    ('markdown', _('Markdown')),
    ('mediawiki', _('mediawiki')),
    ('tex', _('LaTeX'))
)
```

List of supported export formats for project data.

See also: [Export formats](export-formats.md).

### EXPORT_REFERENCE_ODT_VIEWS

Default: `{}`

Dictionary that maps the URI of a view to the path of a custom reference document, which is used by pandoc for the `.odt` export of this view.

See also: [Export formats](export-formats.md).

### EXPORT_REFERENCE_DOCX_VIEWS

Default: `{}`

Dictionary that maps the URI of a view to the path of a custom reference document, which is used by pandoc for the `.docx` export of this view.

See also: [Export formats](export-formats.md).

### EXPORT_REFERENCE_ODT

Default: `None`

Path to a custom reference document, which is used by pandoc for all `.odt` exports (unless a view-specific one is set in `EXPORT_REFERENCE_ODT_VIEWS`).

See also: [Export formats](export-formats.md).

### EXPORT_REFERENCE_DOCX

Default: `None`

Path to a custom reference document, which is used by pandoc for all `.docx` exports (unless a view-specific one is set in `EXPORT_REFERENCE_DOCX_VIEWS`).

See also: [Export formats](export-formats.md).

### EXPORT_PANDOC_ARGS

Default:

```python
{
    'pdf': ['-V', 'geometry:a4paper, margin=1in', '--pdf-engine=lualatex'],
    'rtf': ['--standalone']
}
```

Arguments passed to pandoc when converting documents to different formats.

See also: [Export formats](export-formats.md).

### EXPORT_CONTENT_DISPOSITION

Default: `'attachment'`

Controls how exported files are handled by the browser. With `'attachment'`, the browser downloads the file. With any other value, no `Content-Disposition` header is sent, and the browser can display the file directly.

### EXPORT_MIN_REQUIRED_VERSION

Default: `'2.1.0'`

The minimum RDMO version that is written into the `required` attribute of RDMO XML exports. Instances with an older version will refuse to import the file.

### PROJECT_TABLE_PAGE_SIZE

Default: `20`

Number of projects to display per page in project tables.

### PROJECT_VISIBILITY

Default: `True`

Enables or disables the possibility to make projects visible to all users of the instance (or of certain sites or groups).

### PROJECT_ISSUES

Default: `True`

Enables or disables the issue tracking system for projects.

See also: [Projects](projects.md).

### PROJECT_VIEWS

Default: `True`

Enables or disables the project views feature.

See also: [Projects](projects.md).

### PROJECT_CONTACT

Default: `False`

Enables or disables a contact form in the project interview, which users can use to send a message about the project, the current page or a particular question to the recipients in `PROJECT_CONTACT_RECIPIENTS`.

### PROJECT_CONTACT_RECIPIENTS

Default: `[]`

List of email addresses that receive the messages sent using the contact form (see `PROJECT_CONTACT`).

### PROJECT_FILE_QUOTA

Default: `'10Mb'`

Controls the maximum amount of storage space that can be used by files attached to projects.

See also: [Projects](projects.md).

### PROJECT_SEND_ISSUE

Default: `False`

If `True`, project members can send a task (issue) by email, optionally with the project answers and views as attachments, or to an external service using an issue provider (see `PROJECT_ISSUE_PROVIDERS`). The recipients can be configured with `EMAIL_RECIPIENTS_CHOICES` and `EMAIL_RECIPIENTS_INPUT`.

See also: [E-Mail](email.md).

### PROJECT_INVITE_TIMEOUT

Default: `None`

Time in seconds after which project invitations expire. If `None`, invitations never expire.

### PROJECT_INVITE_USE_PROJECT_SITE

Default: `False`

If `True`, the link in the invitation email uses the domain of the site the project belongs to, instead of the current site. This is useful in a multisite setup.

### PROJECT_SEND_INVITE

Default: `True`

If `True`, an email with an invitation link is sent when a user is invited to a project. If `False`, the invitation is still created, but no email is sent.

See also: [E-Mail](email.md).

### PROJECT_VIEWS_SYNC

Default: `False`

If `True`, the views of a project are automatically synchronized with the views available for its catalog (and site and groups). Users can then no longer add or remove views manually.

### PROJECT_TASKS_SYNC

Default: `False`

If `True`, the tasks of a project are automatically synchronized with the tasks available for its catalog (and site and groups).

### PROJECT_CREATE_RESTRICTED

Default: `False`

If `True`, only users in one of the groups listed in `PROJECT_CREATE_GROUPS` can create new projects (this also applies to copying projects). If `PROJECT_CREATE_GROUPS` is empty, regular users are not able to create projects. Superusers and users with the `projects.add_project` model permission (e.g. members of the `api` group) can always create projects.

See also: [Projects](projects.md).

### PROJECT_CREATE_GROUPS

Default: `[]`

List of group names. If `PROJECT_CREATE_RESTRICTED` is `True`, only members of these groups can create new projects. Has no effect if `PROJECT_CREATE_RESTRICTED` is `False`. For example:

```python
PROJECT_CREATE_RESTRICTED = True
PROJECT_CREATE_GROUPS = ['project_creators']
```

### PROJECT_VALUES_CONFLICT_THRESHOLD

Default: `0.01`

A time delta in seconds for detecting conflicts in project values in case multiple users edit the same project values simultaneously.

### NESTED_PROJECTS

Default: `True`

Enables or disables nested projects.

See also: [Projects](projects.md).

### PROJECT_VALUES_SEARCH_LIMIT

Default: `10`

Maximum number of results when searching for values of other projects in the interview (e.g. to reuse previous answers).

## Plugin Settings

Plugins are configured using lists of `(key, label, class)` tuples, where `key` is a unique identifier, `label` is shown in the user interface and `class` is the dotted Python path to the plugin class.

See also: [Plugins](../plugins/index.md).

### PROJECT_EXPORTS

Default:

```python
[
    ('xml', _('RDMO XML'), 'rdmo.projects.exports.RDMOXMLExport'),
    ('csvcomma', _('CSV (comma separated)'), 'rdmo.projects.exports.CSVCommaExport'),
    ('csvsemicolon', _('CSV (semicolon separated)'), 'rdmo.projects.exports.CSVSemicolonExport'),
    ('json', _('JSON'), 'rdmo.projects.exports.JSONExport'),
]
```

List of supported project export formats.

See also: [Projects](projects.md).

### PROJECT_SNAPSHOT_EXPORTS

Default: `[]`

List of export formats for snapshots, in the same format as `PROJECT_EXPORTS`. When set, the export options are shown for each snapshot.

### PROJECT_IMPORTS

Default:

```python
[
    ('xml', _('RDMO XML'), 'rdmo.projects.imports.RDMOXMLImport'),
]
```

List of supported project import formats.

See also: [Projects](projects.md).

### PROJECT_IMPORTS_LIST

Default: `[]`

List of keys from `PROJECT_IMPORTS` that are shown as separate entries in the project sidebar.

### PROJECT_ISSUE_PROVIDERS

Default: `[]`

List of issue providers, which can be used to send project issues (tasks) to external services, e.g. an issue tracker. Each entry is a `(key, label, class)` tuple.

See also: [Issue providers](../plugins/index.md).

### OPTIONSET_PROVIDERS

Default: `[]`

List of option set providers, which can be used to create dynamic option sets, e.g.:

```python
OPTIONSET_PROVIDERS = [
    ('re3data', _('Repositories from re3data'), 'rdmo_re3data.optionsets.re3data.Re3DataProvider'),
]
```

See also: [Option set providers](../plugins/index.md).

## Validation Settings

### PROJECT_VALUES_VALIDATION

Default: `False`

Enables or disables validation of project values.

### PROJECT_VALUES_VALIDATION_URL

Default: `True`

Enables or disables URL validation.

### PROJECT_VALUES_VALIDATION_INTEGER

Default: `True`

Enables or disables integer validation.

### PROJECT_VALUES_VALIDATION_INTEGER_MESSAGE

Default: `_('Enter a valid integer.')`

Error message for integer validation.

### PROJECT_VALUES_VALIDATION_INTEGER_REGEX

Default: `re.compile(r'^[+-]?\d+$')`

Regular expression for integer validation.

### PROJECT_VALUES_VALIDATION_FLOAT

Default: `True`

Enables or disables float validation.

### PROJECT_VALUES_VALIDATION_FLOAT_MESSAGE

Default: `_('Enter a valid float.')`

Error message for float validation.

### PROJECT_VALUES_VALIDATION_FLOAT_REGEX

Default:

```python
re.compile(r'''
    ^[+-]?            # Optional sign
    (
        \d+           # Digits before the decimal or thousands separator
        (,\d{3})*     # Optional groups of exactly three digits preceded by a comma (thousands separator)
        (\.\d+)?      # Optional decimal part, a dot followed by one or more digits
        |             # OR
        \d+           # Digits before the decimal or thousands separator
        (\.\d{3})*    # Optional groups of exactly three digits preceded by a dot (thousands separator)
        (,\d+)?       # Optional decimal part, a comma followed by one or more digits
    )
    ([eE][+-]?\d+)?$  # Optional exponent part
''', re.VERBOSE)
```

Regular expression for float validation.

### PROJECT_VALUES_VALIDATION_BOOLEAN

Default: `True`

Enables or disables boolean validation.

### PROJECT_VALUES_VALIDATION_BOOLEAN_MESSAGE

Default: `_('Enter a valid boolean (e.g. 0, 1).')`

Error message for boolean validation.

### PROJECT_VALUES_VALIDATION_BOOLEAN_REGEX

Default: `r'(?i)^(0|1|f|t|false|true)$'`

Regular expression for boolean validation.

### PROJECT_VALUES_VALIDATION_DATE

Default: `True`

Enables or disables date validation.

### PROJECT_VALUES_VALIDATION_DATE_MESSAGE

Default: `_('Enter a valid date (e.g. "02.03.2024", "03/02/2024", "2024-02-03").')`

Error message for date validation.

### PROJECT_VALUES_VALIDATION_DATE_REGEX

Default:

```python
re.compile(r'''
    ^(
        \d{1,2}\.\s*\d{1,2}\.\s*\d{2,4}  # Format dd.mm.yyyy
        | \d{1,2}/\d{1,2}/\d{4}          # Format mm/dd/yyyy
        | \d{4}-\d{2}-\d{2}              # Format yyyy-mm-dd
    )$
''', re.VERBOSE)
```

Regular expression for date validation.

### PROJECT_VALUES_VALIDATION_DATETIME

Default: `True`

Enables or disables datetime validation.

### PROJECT_VALUES_VALIDATION_EMAIL

Default: `True`

Enables or disables email validation.

### PROJECT_VALUES_VALIDATION_PHONE

Default: `True`

Enables or disables phone number validation.

### PROJECT_VALUES_VALIDATION_PHONE_MESSAGE

Default: `_('Enter a valid phone number (e.g. "123456" or "+49 (0) 30 123456").')`

Error message for phone number validation.

### PROJECT_VALUES_VALIDATION_PHONE_REGEX

Default:

```python
re.compile(r'''
    ^([+]\d{2,3}\s)?  # Optional country code
    (\(\d+\)\s)?      # Optional area code in parentheses
    [\d\s]*$          # Main number with spaces
''', re.VERBOSE)
```

Regular expression for phone number validation.

## Markdown and Template Settings

### MARKDOWN_TEMPLATES

Default: `{}`

Dictionary that maps a name to a Django template. When `{{ name }}` is used in a Markdown text (e.g. a help text), it is replaced by the rendered template, e.g.:

```python
MARKDOWN_TEMPLATES = {
    'not_empty': 'core/text_blocks/template_for_not_empty.html',
}
```

### MARKDOWN_CLEAN

Default: `False`

If `True`, the HTML generated from Markdown is sanitized using [nh3](https://nh3.readthedocs.io).

### MARKDOWN_CLEAN_KWARGS

Default: `{}`

Keyword arguments passed to `nh3.clean()` when `MARKDOWN_CLEAN` is enabled. See the [nh3 documentation](https://nh3.readthedocs.io) for the available options.

### TEMPLATES_EXECUTE_SCRIPT_TAGS

Default: `False`

If `True`, `<script>` tags in content rendered in the project interview (e.g. in question or page help texts) are executed. We recommend enabling this only if all content editors are trusted.

## Other Settings

### DEFAULT_URI_PREFIX

Default: `'http://example.com/terms'`

URI prefix used to build the URIs of content elements (e.g. attributes, options, conditions, questions, tasks and views) when no URI prefix is set on the element itself.

### USER_API

Default: `True`

Controls whether personal information of users (e.g. username, name and email) is included in the API responses for users and project memberships. If `False`, only the IDs are returned.

### REPLACE_MISSING_TRANSLATION

Default: `False`

If `True`, a missing translation of a content element (e.g. a question text) is replaced with the first available translation, in the order of `LANGUAGES`.
