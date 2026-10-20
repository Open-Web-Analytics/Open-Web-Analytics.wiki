> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[REST API]].

An application password lets a program call OWA's REST API as one of its users. Each user can have any number of them, each with a name, and revoke any one without affecting the others.

The legacy API key still works exactly as it did in 1.x: one key per user, with every request signed using `OWA_AUTH_KEY`. See [[REST API]] for that scheme.

| | Application password | Legacy API key |
|---|---|---|
| How many | Any number per user, each named | One per user |
| Sent as | The `Authorization` header only | `X-API-KEY` header or `apiKey=` parameter, plus a signature |
| Needs `OWA_AUTH_KEY` on the client | No | Yes |
| Access | Read only, or everything the user's role allows | Everything the user's role allows |
| Revoked | One at a time, by the user, an admin or the CLI | Not revocable |
| Stored | As an HMAC; OWA cannot show it again | In plain text |
| Last use recorded | Date and IP address | No |
| Works over plain HTTP | Not by default | Yes |

## Making one

Under **My Preferences → Application Passwords**, give the password a name that says what will use it, choose its access, and select **Add Application Password**. Every role can make passwords for itself.

| Access | Allows |
|---|---|
| Read only | `GET` and `HEAD` requests. The default. |
| Read and write | Every request the user's role allows. |

**The password is shown once**, on the page that answers the form. Copy it then: OWA keeps only an HMAC of it, so neither the user nor an admin can see it again. The page is sent with `Cache-Control: no-store`, and the password never appears in a URL. A lost password cannot be recovered; revoke it and make another.

A password has no expiry. It acts as its user with whatever role that user has at the moment of each request, so a role change applies to the next request.

From the command line, [`app-password-create`](v2-Command-Line-Interface#app-password-create) makes one for any user and prints it to the terminal. It needs the `edit_users` capability. The password is not written to OWA's log; the log records only its id.

## Using one

Send it in the `Authorization` header, either as a Bearer token:

```bash
curl -H "Authorization: Bearer <password>" \
  "https://owa.example.com/api/index.php?owa_rest_params=base/v1/sites"
```

or as HTTP Basic auth with the user's user name, which is what `curl -u` sends:

```bash
curl -u "<user name>:<password>" \
  "https://owa.example.com/api/index.php?owa_rest_params=base/v1/sites"
```

With Basic auth, the user name must be the password's owner.

Only the `Authorization` header is read. A password sent as `apiKey=`, `X-API-KEY` or any other parameter is not recognised. The next and previous page links in a paged result carry no credential; send the header again on each request.

A password is accepted on REST API requests only. It does not sign in to the web interface or the command line.

### When a request is refused

A request whose `Authorization` header carries an application password either authenticates with it or gets a **401**. It does not fall back to the API key or to a signed-in session. It is refused when:

- application passwords are turned off (`app_passwords_enabled`)
- the request did not arrive over HTTPS and `app_passwords_require_https` is on
- the password is wrong or has been revoked
- Basic auth names a user other than the password's owner
- the password is read only and the request is not a `GET` or `HEAD`
- its user has been deleted

A Basic auth header whose password is not shaped like an application password is ignored rather than refused, so an install behind site-wide HTTP Basic auth works as before.

### HTTPS behind a proxy

OWA counts a request as HTTPS when PHP sees `HTTPS=on`, or the proxy in front sends `X-Forwarded-Proto: https` or `X-Forwarded-Port: 443`. An install whose proxy terminates TLS and sends neither refuses every application password until the proxy is configured to send one.

On a development install without TLS, turn off `app_passwords_require_https`.

### The Authorization header has to reach PHP

Apache running PHP through PHP-FPM (`mod_proxy_fcgi`), FastCGI or CGI does not pass the `Authorization` header to PHP by default, and every request then answers 401 as if the password were wrong. OWA's own `.htaccess` passes it on:

```apache
<IfModule mod_setenvif.c>
    SetEnvIfNoCase ^Authorization$ "(.+)" HTTP_AUTHORIZATION=$1
</IfModule>
```

That needs Apache to read `.htaccess` with `AllowOverride FileInfo`, which the `api/` rewrite rules in the same file need too. An install that does not use `.htaccess` (`AllowOverride None`) needs that line, or this one, in the server or virtual host configuration:

```apache
# Apache 2.4.13 or later
CGIPassAuth On
```

OWA reads the header from `HTTP_AUTHORIZATION`, `REDIRECT_HTTP_AUTHORIZATION`, or, for Basic auth a server has already parsed, `PHP_AUTH_USER` and `PHP_AUTH_PW`. nginx passes it to PHP-FPM without any setting.

## Seeing and revoking them

The **My Preferences → Application Passwords** list shows each password's name, access, when it was made, when it was last used and from which IP address. **Revoke** deletes it, and anything using it gets a 401 on its next request.

An admin with the `edit_users` capability sees the same list on that user's edit screen, with a **Revoke** button for each. An admin cannot make a password for another user, and never sees one.

From the command line: [`app-password-list`](v2-Command-Line-Interface#app-password-list) shows a user's passwords with their ids, and [`app-password-revoke`](v2-Command-Line-Interface#app-password-revoke) revokes one by id, or all of them with `--all`.

**Deleting a user deletes their application passwords.** A user name can be given to a new account later, and that account does not inherit them.

**Last used** is updated at most once a minute per password. The IP address is the rightmost public address in `X-Forwarded-For`, which is the one the nearest proxy added, or the connection's address when there is none.

## How they are stored

A password is 44 letters and digits. The first 12 are its id, which is not secret: it is what the list, the CLI and the log show. OWA stores an HMAC-SHA256 of the whole password, keyed with `OWA_AUTH_KEY` and `OWA_AUTH_SALT` from `owa-config.php`, and compares with a constant-time check. The table is `owa_app_password`.

**Changing `OWA_AUTH_KEY` or `OWA_AUTH_SALT` makes every application password stop working**, including through [`reset-secrets`](v2-Command-Line-Interface#reset-secrets). Their rows stay in the lists until revoked; each user has to make new ones.

## Settings

Both are install-wide, under **Main Configuration → REST API**.

> The table below is generated from the code. To change it, change the code; an edit to a generated section is overwritten.

<!-- BEGIN GENERATED: settings-rest_api -->

**REST API**

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `app_passwords_enabled` | `true` | boolean | install | database | **Allow Application Passwords** — Whether REST API requests can authenticate with an application password, which each user makes under My Preferences. Off refuses every one; the passwords are kept and work again when it is turned back on. The legacy API key is not affected. |
| `app_passwords_require_https` | `true` | boolean | install | database | **Application Passwords Need HTTPS** — Whether an application password is refused on a request that did not arrive over HTTPS. Turn off only on a development install without TLS. |

<!-- END GENERATED: settings-rest_api -->
