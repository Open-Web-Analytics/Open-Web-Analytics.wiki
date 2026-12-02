> **This page documents OWA 1.x. It has been superseded by the 2.0 documentation: see [[Settings API|Settings-API]].**

# Settings API

How a module reads and writes settings. Settings can be set once for the whole
installation, or per Observation Profile, Property or Organization — see
[[Organizations, Properties and Profiles|v1-Organizations-Properties-and-Profiles]]
for what those are.

## Reading

```php
\OWA\Core\CoreAPI::getSetting( $module, $name, $scopeType = '', $scopeId = '', $inherit = true );
```

**Existing calls do not need changing.** With no scope it returns the
install-wide value, exactly as it always did:

```php
$value = \OWA\Core\CoreAPI::getSetting( 'base', 'excluded_ips' );
```

### Reading a scoped setting

`$scopeType` is `profile`, `property` or `organization`, and `$scopeId` is that
thing's id. A Profile that has no value of its own inherits from its Property,
and a Property from the Organization:

```php
// The effective value for this Profile, wherever it comes from.
$value = \OWA\Core\CoreAPI::getSetting( 'base', 'excluded_ips', 'profile', $siteId );
```

The chain is **Profile → Property → Organization → installation**. The first
scope that owns a value answers.

### Asking whether one scope owns a value

Pass `$inherit = false` to ask a different question — *does this scope set this
itself?* — rather than *what is the effective value?*

```php
$own = \OWA\Core\CoreAPI::getSetting( 'base', 'excluded_ips', 'profile', $siteId, false );
```

It returns `null` instead of falling through to the parent. This is what you
want when drawing an override form: you need to know whether the field is empty
or inheriting, and the effective value cannot tell you which.

## Writing

```php
\OWA\Core\CoreAPI::setScopedSetting( $scopeType, $scopeId, $module, $name, $value );
```

Install-wide writes are unchanged:

```php
\OWA\Core\CoreAPI::persistSetting( $module, $name, $value );
```

## A scoped setting can hold `false`; an install-wide one cannot

This is the difference most likely to catch you when moving a module's settings
to per-Profile.

The install-wide store says "not set" by **omitting** the key, so writing
`false` there erases the setting rather than storing it. Absent and `false` are
the same statement.

Scoped settings are rows, and store `false` as a value. They have to: an
override of `false` must be able to beat a parent's `true`, and it cannot do
that if writing `false` reads as "no opinion".

So if your module has a boolean setting and you make it per-Profile, a Profile
that turns the setting **off** now genuinely turns it off, where the same write
install-wide would have reverted it to the default.

## Which settings are per-Profile today

`excluded_ips`, `anonymize_ips`, `resolve_hosts`, `log_named_users`,
`announce_visitors` and `notice_email`.

## Constants win

A setting defined as a constant in `owa-config.php` overrides the stored value
on every boot, and the options screen says so when an edit would be overridden.
See [[Configuration|v1-Configuration]].

## Related

- [[Creating A New Module|v1-Creating-A-New-Module]]
- [[Configuration|v1-Configuration]] — the constants an installation can set
- [[Organizations, Properties and Profiles|v1-Organizations-Properties-and-Profiles]]
