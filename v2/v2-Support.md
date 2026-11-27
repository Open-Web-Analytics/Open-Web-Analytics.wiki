> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Support]].

OWA is supported by its authors and its community of users. There is no formal end-user support. Please be respectful when filing issues.

**Before filing an issue**, work through [[Troubleshooting|v2-Troubleshooting]]. An issue without the information below may be closed.

## Filing an issue

Open an issue at [github.com/Open-Web-Analytics/Open-Web-Analytics/issues](https://github.com/Open-Web-Analytics/Open-Web-Analytics/issues) and include:

- the output of `php cli.php cmd=instance-info`, which names the OWA and PHP versions and checks the environment;
- the database server and its version, such as MySQL 8.0.39 or MariaDB 10.11.9;
- the lines of OWA's error log around the problem, with `OWA_DEBUG` on if you can reproduce it (see [[Troubleshooting|v2-Troubleshooting#debug-logging]]);
- the web server, and whether the server's role is anything but `full`;
- the steps that reproduce the problem.

`instance-info` prints the public URL and the database name and host. Remove those, and anything else you do not want public, before posting.

## Security issues

Do not open a public issue for a vulnerability. Report it privately through GitHub's [private vulnerability reporting](https://github.com/Open-Web-Analytics/Open-Web-Analytics/security/advisories/new), or to security@openwebanalytics.com.

2.0.x receives security fixes.

## Changes from 1.x

- For an issue after an upgrade from 1.x, say which 1.14 release you upgraded from and include the output of `cmd=core-update-schema`.
- 1.14.x also receives security fixes. Releases before 1.14 do not.
