> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[REST API]].

An application password lets a script or another application call OWA's REST API as one of its users, without that user's login password. A user can have any number of them, each with a name, and revoke any one without affecting the others.

2.0 does not accept the 1.x API key. A request that carries an API key or a request signature, as the `apiKey` or `signature` parameter (with or without the `owa_` prefix) or the `X-API-KEY` or `X-SIGNATURE` header, gets a **401** whose message names application passwords, even if it also carries a valid application password or a signed-in session. A script or integration that called the 1.x API with a key, such as a WordPress plugin making server-side calls, needs an application password in the `Authorization` header instead.

## Making one

1. Select **Settings**, then **Application passwords** under **My preferences**.
2. Select **Add Application Password**.
3. In the **Add an application password** dialog, enter a **Name** that says what will use it, choose its **Access**, and enter **Your password**: the one you sign in with.
4. Select **Create**. A missing or wrong password is refused with **That is not your password.**, and nothing is made.
5. Copy the password from the dialog, then select **Done**.

Every signed-in role can make passwords for itself.

<!-- BEGIN GENERATED: app-password-access -->

| Access | `scope=` | Allows |
|---|---|---|
| **Read only** | `read` | `GET` and `HEAD` requests |
| **Read and write** | `full` | Every request the user's role allows |

<!-- END GENERATED: app-password-access -->

**Read only** is the default, in the dialog and in `app-password-create`.

**The password is shown once**, in the dialog. OWA keeps only an HMAC of it, so neither the user nor an admin can see it again. A lost password cannot be recovered; revoke it and make another.

The dialog creates the password through `base.myAppPasswordCreateAjax`, which accepts only a signed-in browser session. An application password cannot be used to make another password. The answer is sent with `Cache-Control: private, no-store`, and the password never appears in a URL.

![The Add an application password dialog showing a new password and its Copy button](images/v2/app-passwords-dialog.png)

A password has no expiry. It acts as its user with whatever role that user has at the moment of each request, so a role change applies to the next request.

From the command line, [`app-password-create`](v2-Command-Line-Interface#app-password-create) makes one for any user and prints it to the terminal, without asking for a password. It needs the `edit_users` capability, and its access defaults to read only. OWA's log records only the password's id, never the password.

**Every password made is announced to its account**, on the web or from the command line. An e-mail to the account's address names the password, its access, when it was made and from where (the client's IP address, or "the command line on the server"), with a link that revokes it; see [Seeing and revoking them](#seeing-and-revoking-them). It never holds the password. When no e-mail is sent, because the account has no address or mail is not configured or fails, the account's bell gets **An application password,** *name***, was made for your account.** instead, and `app-password-create` says so.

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

Only the `Authorization` header is read. A password sent in any other parameter or header is not recognised, and one sent as `apiKey` or `X-API-KEY` is refused as an API key. The next and previous page links in a paged result carry no credential; send the header again on each request.

A password is accepted on REST API requests only. The admin and report screens accept only a signed-in session, and the command line runs without one.

### When a request is refused

A request whose `Authorization` header carries an application password either authenticates with it or gets a **401**. It does not fall back to a signed-in session. It is refused when:

- application passwords are turned off (`app_passwords_enabled`)
- the request did not arrive over HTTPS and `app_passwords_require_https` is on
- the password is wrong or has been revoked
- Basic auth names a user other than the password's owner
- the password is read only and the request is not a `GET` or `HEAD`
- its user has been deleted

A Basic auth header whose password is not shaped like an application password is ignored rather than refused, so an install behind site-wide HTTP Basic auth works as before.

### HTTPS behind a proxy

OWA counts a request as HTTPS when PHP sees `HTTPS=on` or `SERVER_PORT` 443, or the proxy in front sends `X-Forwarded-Proto: https` or `X-Forwarded-Port: 443`. An install whose proxy terminates TLS and sends none of these refuses every application password until the proxy is configured to send one.

On a development install without TLS, turn off `app_passwords_require_https`.

### The Authorization header has to reach PHP

Apache running PHP through PHP-FPM (`mod_proxy_fcgi`), FastCGI or CGI does not pass the `Authorization` header to PHP by default, and every request then answers 401 as if the password were wrong. OWA's own `.htaccess` passes it on:

```apache
<IfModule mod_setenvif.c>
    SetEnvIfNoCase ^Authorization$ "(.+)" HTTP_AUTHORIZATION=$1
</IfModule>
```

That needs Apache to read `.htaccess`, with `AllowOverride AuthConfig FileInfo` or `All`; see [[Technical Requirements|v2-Technical-Requirements#web-server]]. An install that does not use `.htaccess` (`AllowOverride None`) needs that line, or this one, in the server or virtual host configuration:

```apache
# Apache 2.4.13 or later
CGIPassAuth On
```

OWA reads the header from `HTTP_AUTHORIZATION`, `REDIRECT_HTTP_AUTHORIZATION`, or, for Basic auth a server has already parsed, `PHP_AUTH_USER` and `PHP_AUTH_PW`. nginx passes it to PHP-FPM without any setting.

## Seeing and revoking them

The **Application Passwords** screen lists each password's **Name**, **Access**, when it was **Created**, when it was **Last used** and **From** which IP address. **Revoke** asks for confirmation, then deletes the password. Anything using it gets a 401 on its next request.

An admin with the `edit_users` capability sees the same list in the **Application Passwords** section of that user's edit screen (**Settings → Organization → Users**, then the user), with a **Revoke** button for each. An admin cannot make a password for another user on the web screens, and never sees one.

The link in the e-mail sent when a password is made works signed out. Opening it asks **Revoke** *name***?** with a **Revoke** button, and only the button revokes, so a mail scanner that opens the link revokes nothing. Once the password is revoked, the link revokes nothing.

**A password change revokes no application password.** After a change, through a reset link, **User profile** or `cmd=change-password`, an account that has any gets a bell notice, **Your password was changed. Review your** *n* **application passwords.**, which links to this screen on an HTTPS install.

From the command line: [`app-password-list`](v2-Command-Line-Interface#app-password-list) shows a user's passwords with their ids, and [`app-password-revoke`](v2-Command-Line-Interface#app-password-revoke) revokes one by id, or all of them with `--all`.

**Deleting a user deletes their application passwords.** A user name can be given to a new account later, and that account does not inherit them.

**Last used** is updated at most once a minute per password. The IP address is the rightmost public address in `X-Forwarded-For`, which is the one the nearest proxy added, or the connection's address when there is none.

## How they are stored

A password is 44 letters and digits. The first 12 are its id, which is not secret: it is what the list, the CLI and the log show. OWA stores an HMAC-SHA256 of the whole password, keyed with `OWA_AUTH_KEY` and `OWA_AUTH_SALT` from `owa-config.php`, and compares with a constant-time check. The table is `owa_app_password`.

**Changing `OWA_AUTH_KEY` or `OWA_AUTH_SALT` makes every application password stop working**, including through [`reset-secrets`](v2-Command-Line-Interface#reset-secrets). Their rows stay in the lists until revoked; each user has to make new ones.

## Settings

Both are install-wide, under **REST API** on **Settings → Server configuration → General**.

> The table below is generated from the code. To change it, change the code; an edit to a generated section is overwritten.

<!-- BEGIN GENERATED: settings-rest_api -->

**REST API**

| Setting | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|
| `app_passwords_enabled` | `true` | boolean | install | database | **Allow Application Passwords** — Whether REST API requests can authenticate with an application password, which each user makes under My Preferences. Off refuses every one; the passwords are kept and work again when it is turned back on. |
| `app_passwords_require_https` | `true` | boolean | install | database | **Application Passwords Need HTTPS** — Whether an application password is refused on a request that did not arrive over HTTPS. Turn off only on a development install without TLS. |

<!-- END GENERATED: settings-rest_api -->
