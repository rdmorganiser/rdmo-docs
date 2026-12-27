# Django-allauth

RDMO uses the excellent [django-allauth](http://www.intenct.nl/projects/django-allauth) as its main authorization library. It enables workflows for user registration and password retrieval, as well as authentication from 3rd party sites using OAUTH2.

The library should be installed in RDMO using:

```bash
pip install rdmo[allauth]
```

## Accounts

To enable regular accounts in RDMO add:

```python
ACCOUNT = True
ACCOUNT_SIGNUP = True
ACCOUNT_TERMS_OF_USE = False

INSTALLED_APPS += [
    'allauth',
    'allauth.account',
]

AUTHENTICATION_BACKENDS.append('allauth.account.auth_backends.AuthenticationBackend')
MIDDLEWARE.append('allauth.account.middleware.AccountMiddleware')
```

to your `config/settings/local.py`. The setting `ACCOUNT = True` enables the general django-allauth features in RDMO, while `ACCOUNT_SIGNUP = True` enables new users to register with your RDMO instance. `ACCOUNT_TERMS_OF_USE = False` disables the Terms of Use. If you set it to `True` every registering user will have to agree to your policy. The last lines enable django-allauth to be used by RDMO.

The behavior of `django-allauth` can be further configured by the settings documented in the [django-allauth documentation](https://django-allauth.readthedocs.io/en/latest/#contents). RDMO sets some defaults, which can be found in [rdmo/rdmo/core/settings.py](https://github.com/rdmorganiser/rdmo/blob/main/rdmo/core/settings.py) in the `rdmo` package.

## Social accounts

In order to use 3rd party accounts (facebook, github, etc.) with RDMO add:

```python
ACCOUNT = True
ACCOUNT_SIGNUP = True
SOCIALACCOUNT = True
SOCIALACCOUNT_SIGNUP = False
SOCIALACCOUNT_AUTO_SIGNUP = False

INSTALLED_APPS += [
    'allauth',
    'allauth.account',
    'allauth.socialaccount',
    'allauth.socialaccount.providers.facebook',
    'allauth.socialaccount.providers.github',
    'allauth.socialaccount.providers.google',
    'allauth.socialaccount.providers.orcid',
    'allauth.socialaccount.providers.twitter',
    ...
]

AUTHENTICATION_BACKENDS.append('allauth.account.auth_backends.AuthenticationBackend')
MIDDLEWARE.append('allauth.account.middleware.AccountMiddleware')
```

to your `config/settings/local.py`. Set `SOCIALACCOUNT = True` to display the social account options in RDMO. Include the app for each [provider](https://docs.allauth.org/en/latest/socialaccount/providers/index.html) you use in `INSTALLED_APPS`.

The example above disables new social account registrations with [`SOCIALACCOUNT_SIGNUP = False`](../settings.md#socialaccount-signup). If you enable registration, [`SOCIALACCOUNT_AUTO_SIGNUP`](../settings.md#socialaccount-auto-signup) controls the signup form:

- `False` (the RDMO default) shows the form even when the provider supplies an email address.
- `True` lets django-allauth skip the form when the provider supplies the required information and there is no conflict, such as a duplicate email address.

If your institution manages accounts centrally, review [`LOGIN_FORM`](../settings.md#login-form), [`PROFILE_UPDATE`](../settings.md#profile-update) and [`PROFILE_DELETE`](../settings.md#profile-delete). These control the visibility of the local login form and whether users can edit or delete their profiles. Test the provider login before hiding the local login form.

Once the installation is complete, the credentials of your OAUTH provider need to be entered in the admin interface. This is covered in the [administration chapter](../../administration/allauth) of this documentation.

### Email authentication

When social accounts are enabled after users have been already created by admins or via the registration, those existing users need to connect their existing account manually to the respective social account. If they just log in via the social provider, a separate (and usually unwanted) account will be created. To prevent this, django-allauth provides the following settings:

```python
SOCIALACCOUNT_EMAIL_AUTHENTICATION = True               # match provider emails to existing accounts
SOCIALACCOUNT_EMAIL_AUTHENTICATION_AUTO_CONNECT = True  # create permanent connection for matched socialaccounts and users
```

With this configuration the email provided by the social provider will be used to match an existing account. **Using this implies that the provider is fully trusted to provide only validated email addresses.** If the provider yields the email of an existing user for a social login attempt by someone else, this person will be able to take over that account. Only email addresses that the provider marks as verified are used for matching, so it is crucial that this flag can be trusted. This is particularly dangerous with self-hosted or generic OpenID Connect providers (e.g. Keycloak), where users might be able to change their email address without verification, or where the `email_verified` claim is not set correctly.

`SOCIALACCOUNT_EMAIL_AUTHENTICATION_AUTO_CONNECT = True` additionally connects the social account to the matched user on the first login. Without it, the user is only logged in, but the accounts are not connected. If the email address changes later (at the provider or in RDMO), the existing account can no longer be found, and the next social login will either create a new account or be rejected (if `SOCIALACCOUNT_SIGNUP = False`).

Please note that if the email address of the existing account has not been verified in RDMO (e.g. for accounts created by admins), django-allauth will remove the password of that account on the first social login. Afterwards, the user can only log in via the social provider.

Instead of the global setting above, it can also be enabled selectively per provider. Example configuration for GitHub:

```python
SOCIALACCOUNT_EMAIL_AUTHENTICATION_AUTO_CONNECT = True  # only available as a global setting
SOCIALACCOUNT_PROVIDERS = {
    'github': {
        'EMAIL_AUTHENTICATION': True,  # match provider emails to existing accounts for this provider
    }
}
```

Alternatively, email authentication can be enabled for a single social application in the admin interface by adding `{"email_authentication": true}` to the *Settings* field of the respective social application. This takes precedence over the settings in `config/settings/local.py`.

### Groups

RDMO can be configured to add users from certain 3rd party accounts automatically to certain groups, e.g. 

```
SOCIALACCOUNT_GROUPS = {
    'gitlab': ['gitlab'],
    'orcid': ['orcid']
}
```

This can be used to [restrict project creation](../projects) based on authentication method.


## Other 3rd party authentication solutions

### Generic OpenID Connect provider

The generic `openid_connect` provider from `django-allauth` allows for an easy configuration of multiple OpenID Connect providers. 

In addition to the settings for Social accounts above, a few extra settings are required in the `config/settings/local.py` for this provider. Please note the [django-allauth docs on openid-connect](https://docs.allauth.org/en/latest/socialaccount/providers/openid_connect.html#openid-connect) for the source of the following information: 
```py
SOCIALACCOUNT_PROVIDERS = {
    "openid_connect": {
        "APPS": [
            {
                "provider_id": "my-server",
                "name": "My Login Server",
                "client_id": "your.service.id",
                "secret": "your.service.secret",
                "settings": {
                    "server_url": "https://my.server.example.com",
                    # Optional token endpoint authentication method.
                    # May be one of "client_secret_basic", "client_secret_post"
                    # If omitted, a method from the the server's
                    # token auth methods list is used
                    "token_auth_method": "client_secret_basic",
                },
            },
            {
                "provider_id": "other-server",
                "name": "Other Login Server",
                "client_id": "your.other.service.id",
                "secret": "your.other.service.secret",
                "settings": {
                    "server_url": "https://other.server.example.com",
                },
            },
        ]
    }
}
```
and add the provider to `INSTALLED_APPS`
```py
INSTALLED_APPS += [
    'allauth.socialaccount.providers.openid_connect',
]
```

If you already initialized the database before adding the django-allauth apps, run [`python manage.py migrate`](../databases.md#initializing-the-database) again to apply any pending migrations.

If your OpenID Connect provider uses a private certificate authority, the RDMO process must trust that authority when connecting to the provider. For deployments using Requests, set [`REQUESTS_CA_BUNDLE`](https://requests.readthedocs.io/en/latest/user/advanced/#ssl-cert-verification) in the service environment to the path of a PEM bundle containing the private CA and any other CAs the service needs. Keep certificate verification enabled.

The **OpenID Connect** callback URL for each configured server will use the  `provider_id` as the `{id}` in `accounts/{id}/login/callback/`.

### Keycloak as a socialaccount provider

A [keycloak](https://www.keycloak.org/) instance can be enabled as a generic `openid_connect` 
 [socialaccount provider](https://docs.allauth.org/en/latest/socialaccount/providers/keycloak.html) via `django-allauth`. The main motivation for using this is that it enables the option to login with the institutional [DFN-AAI](https://doku.tid.dfn.de/de:dfnaai:start) Identity Providers (SAML) and another 3rd party provider (OIDC, such as ORCID) at the same time in RDMO. Information about the setup and configuration of a keycloak instance can be found in [Keycloack guides](https://www.keycloak.org/guides#getting-started). The instance can be configured with a realm specific for RDMO.


### NFDI-AAI Community AAI solutions

For RDMO service providers that are related to a NFDI Consortium, there might be the possibility to join a Community AAI solution in the context of the [NFDI-AAI](http://nfdi-aai.de/) project. These Identity Providers support both SAML and OIDC, where the OIDC can be readily configured in RDMO via the [generic `openid_connect` provider](#generic-openid-connect-provider) from `django-allauth`.

### SAML supported by socialaccount provider

Recently, a SAML provider app has been implemented in `django-allauth` as well. This allows one to configure and enable a SAML and OIDC Identity Providers in parallel from within the RDMO deployment. However, so far, this feature has not been tested in the RDMO Community. Please find the [django-allauth docs on SAML](https://docs.allauth.org/en/latest/socialaccount/providers/saml.html#saml) for more information.
