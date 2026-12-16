# API

RDMO has an API which can be used to retrieve data in a machine readable manner. The API can be accessed with any http speaking tool that is able to provide the necessary authentication token in the request's header. In the following examples we will use `curl`.

## Authentication

The recommended way to access RDMO using its programmable API, is by using authentication tokens.

### Admin Issues Tokens

A token can always be created in the admin interface under **AUTH TOKEN / Tokens**.

To create a token, click **Add token** on the button at the right and:

1. Select the **user** for the new token.
2. Save the token.

The created token can be used instead of the username and the password when making HTTP requests from a non-browser client. The token needs to be provided in the HTTP header in following form.

```text
Authorization: Token $YOUR_TOKEN
```

Requests without valid credentials are rejected, depending on the endpoint with status code 401 or 403. Most endpoints additionally check the model permissions of the user, in which case an authenticated user without the required permission receives status code 403. A `Superuser` has all permissions, other users need to be granted the corresponding permissions (e.g. through a group).

### User Issued Tokens

Administrators can set `ACCOUNT_ALLOW_USER_TOKEN = True` in `local.py`.
Then users can create and refresh tokens on their own at `API Token` in the user menu or browsing to `https://$YOUR_RDMO/account/token/`.

**Note:** If you use single-sign-on as access control, an API token bypasses that.

### Basic Authentication, Session Authentication

Additional supported are [the 'Basic' HTTP Authentication Scheme](https://www.rfc-editor.org/info/rfc7617/), and session-based authentication.
These are used by the Web-App parts of RDMO.
While techically available, they are not recommended for using the API.

## API Layout / OpenAPI

RDMO describes its API using the [OpenAPI](https://www.openapis.org/) 3 specification. The description is generated with [drf-spectacular](https://drf-spectacular.readthedocs.io/), which also provides the interactive documentation pages and the machine-readable schema.

The interactive documentation can help you to design API queries because it gives a well-arranged overview of all the available endpoints and query parameters. It also serves as the reference for the filters that each endpoint provides.

### Installation

drf-spectacular is an optional dependency of RDMO, installed with the `openapi` extra. Without it the API itself works, but neither the schema nor the documentation pages are available, because `rdmo.core.urls.v1` only registers them if the `drf_spectacular` app is installed.

1. Install the extra in the virtual environment of your RDMO installation:

   ```bash
   source env/bin/activate
   pip install "rdmo[openapi]"
   ```

   The extra installs `drf-spectacular` together with `drf-spectacular-sidecar`, so that the static files of Swagger UI and ReDoc are served by your own instance and not from a content delivery network.

2. Add the installed apps and the schema class to `config/settings/local.py`:

   ```python
   INSTALLED_APPS += [
       'drf_spectacular',
       'drf_spectacular_sidecar',
   ]

   REST_FRAMEWORK['DEFAULT_SCHEMA_CLASS'] = 'drf_spectacular.openapi.AutoSchema'
   ```

   `drf_spectacular` provides the views and templates, `drf_spectacular_sidecar` provides the static files for the documentation pages. `DEFAULT_SCHEMA_CLASS` is required as well: without it, schema generation fails with `AssertionError: Incompatible AutoSchema used on View ...`.

3. Nothing needs to be changed in `urls.py` if you use the `urls.py` from the `rdmo-app` template. It includes `rdmo.core.urls.v1`, which adds the OpenAPI urls when `drf_spectacular` is installed:

   ```python
   path('api/v1/', include('rdmo.core.urls.v1')),
   ```

4. Collect the static files, at least in production, e.g. together with the usual `collectstatic` run:

   ```bash
   python manage.py collectstatic
   ```

5. Restart the application server.

RDMO already ships a default `SPECTACULAR_SETTINGS` dictionary in `rdmo.core.settings` (title, sidecar assets, collapsed tags and a preprocessing hook that hides the `management` and `overlays` endpoints). You only need to add your own `SPECTACULAR_SETTINGS` to `config/settings/local.py` if you want to change this behaviour.

### Documentation Pages and Schema

After the installation the following urls are available:

* `http://$YOUR_RDMO/api/v1/swagger/` – the interactive Swagger UI page,
* `http://$YOUR_RDMO/api/v1/redoc/` – the same API documentation rendered with ReDoc,
* `http://$YOUR_RDMO/api/v1/schema/` – the OpenAPI 3 schema itself.

The Swagger UI and ReDoc pages require a logged in user. The schema endpoint is authenticated as well and accepts either the session of a logged in user or the token in the `Authorization` header described above. Without a `format` parameter the schema is returned as YAML, `?format=json` returns JSON:

```bash
curl -LH "Authorization: Token $YOUR_TOKEN" \
    "http://$YOUR_RDMO/api/v1/schema/?format=json"
```

`http://$YOUR_RDMO/api/v1/` redirects to the API overview page (login required), which links all three pages.

The schema can also be generated without a running server, e.g. for further processing or to diff two versions of the API:

```bash
python manage.py spectacular --file schema.yml
```

Add `--validate` to check the generated schema for errors.

### API Structure

Users and Authentication (requires admin permissions)
```text
/api/v1/accounts/users
/api/v1/accounts/users/{id}

/api/v1/core/groups
/api/v1/core/groups/{id}

/api/v1/core/sites
/api/v1/core/sites/{id}
```

Content Management (requires management permissions)
```
/api/v1/conditions/conditions
/api/v1/conditions/conditions/{id}

/api/v1/domain/attributes
/api/v1/domain/attributes/{id}

/api/v1/options/optionsets
/api/v1/options/optionsets/{id}
/api/v1/options/options
/api/v1/options/options/{id}

/api/v1/questions/catalogs
/api/v1/questions/catalogs/{id}
/api/v1/questions/pages
/api/v1/questions/pages/{id}
/api/v1/questions/questions
/api/v1/questions/questionsets
/api/v1/questions/questionsets/{id}
/api/v1/questions/questions/{id}
/api/v1/questions/sections
/api/v1/questions/sections/{id}

/api/v1/tasks/tasks
/api/v1/tasks/tasks/{id}

/api/v1/views/views
/api/v1/views/views/{id}
```

Project Management (available to every user)
```text
/api/v1/projects/projects
/api/v1/projects/projects/{id}
/api/v1/projects/snapshots
/api/v1/projects/snapshots/{id}
/api/v1/projects/values
/api/v1/projects/values/{id}
```

The API structure is roughly determined by the element types of which data can be fetched. The `{id}` placeholder at the end of the URLs is indicating that an element ID can be provided to fetch data of a distinct single element. So basically we have two types of requests. The first returning lists of elements and the second returning single elements. Many of the endpoints provide multiple filter functions that are accessible using request parameters. If you for example would like to retrieve information about the admin user you could use `?username=admin` as filter parameter at the end of the url.

## Curl Request Examples

The examples use `curl` and assume that the base URL of your instance and the API token are exported once:

```bash
RDMO_URL="https://rdmo.example.org"
RDMO_TOKEN="your-token"
```

Every request sends the token in the `Authorization` header. A good first request is the user that belongs to the token, since it checks URL and token in one go:

```bash
curl -H "Authorization: Token $RDMO_TOKEN" \
    "$RDMO_URL/api/v1/accounts/users/current/"
```

The examples use URLs with a trailing slash. If the slash is omitted, Django answers with status code 301 and redirects to the URL with the slash; `curl -L` follows that redirect. The responses are JSON.

Most list endpoints return a plain JSON array. The list of projects is the exception: it is paginated and returns an object with `count`, `next`, `previous` and `results`, so use `?page=2` to fetch the next page.

1. A single project with the id 1

   ```bash
   curl -H "Authorization: Token $RDMO_TOKEN" \
       "$RDMO_URL/api/v1/projects/projects/1/"
   ```

2. A list of all projects the user can access

   ```bash
   curl -H "Authorization: Token $RDMO_TOKEN" \
       "$RDMO_URL/api/v1/projects/projects/"
   ```

3. A list of projects filtered by title. `--data-urlencode` lets curl encode the value, so spaces and special characters do not need to be encoded by hand:

   ```bash
   curl -G -H "Authorization: Token $RDMO_TOKEN" \
       --data-urlencode "title=Demo project" \
       "$RDMO_URL/api/v1/projects/projects/"
   ```

   Use `search` instead of `title` to match parts of the title and the description.

4. All values (answers) of the project with the id 1

   ```bash
   curl -H "Authorization: Token $RDMO_TOKEN" \
       "$RDMO_URL/api/v1/projects/projects/1/values/"
   ```

   Add `attribute__uri` to fetch only the values of one attribute (replace the URI with one from your instance), again encoded by curl:

   ```bash
   curl -G -H "Authorization: Token $RDMO_TOKEN" \
       --data-urlencode "attribute__uri=https://example.org/terms/attributes/demo" \
       "$RDMO_URL/api/v1/projects/projects/1/values/"
   ```

5. The memberships of the project with the id 1, i.e. which user has which role in the project. The users endpoint itself cannot be filtered by project.

   ```bash
   curl -H "Authorization: Token $RDMO_TOKEN" \
       "$RDMO_URL/api/v1/projects/projects/1/memberships/"
   ```

6. A list of options belonging to an optionset, identified by the URI of the optionset (replace the URI with one from your instance)

   ```bash
   curl -G -H "Authorization: Token $RDMO_TOKEN" \
       --data-urlencode "optionsets__uri=https://example.org/terms/optionsets/demo" \
       "$RDMO_URL/api/v1/options/options/"
   ```

7. A list of options having a certain URI (again, use a URI from your instance)

   ```bash
   curl -G -H "Authorization: Token $RDMO_TOKEN" \
       --data-urlencode "uri=https://example.org/terms/options/demo/yes" \
       "$RDMO_URL/api/v1/options/options/"
   ```

8. A list of users filtered by username

   ```bash
   curl -G -H "Authorization: Token $RDMO_TOKEN" \
       --data-urlencode "username=admin" \
       "$RDMO_URL/api/v1/accounts/users/"
   ```

## RDMO Client

There is an RDMO Client written in Python which may help you to get started using the API. It is available on [GitHub](https://github.com/rdmorganiser/rdmo-client).
