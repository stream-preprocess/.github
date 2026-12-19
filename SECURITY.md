# Security Policy

## Supported Versions

Security fixes are provided for the latest release of each package under the `stream-preprocess` organization (prior to the first tagged release, `dev-master` is supported).

In principle, security support is limited to PHP versions currently listed as supported on [PHP Supported Versions](https://www.php.net/supported-versions.php).

## Reporting a Vulnerability

Please do not report security vulnerabilities through public GitHub issues.

Instead, please report them using one of the following private channels:

- GitHub [Private Vulnerability Reporting](https://github.com/stream-preprocess/stream-preprocess/security/advisories/new) on `stream-preprocess/stream-preprocess`
- Email to [tadsan@zonu.me](mailto:tadsan@zonu.me)

Include as much relevant detail as possible—such as the affected package, version, PHP version, reproduction steps, and potential impact—to help investigate and address the issue.

## Response and Disclosure

We aim to acknowledge receipt of your report within a few days and will keep you updated as we investigate and prepare a fix. Please keep vulnerability details confidential until a coordinated fix has been released.

## Scope

The following are generally out of scope unless caused by a flaw in this project's own implementation:

- Vulnerabilities in calling applications that pass untrusted input (such as unvalidated file paths) to `include`, `require`, or filesystem functions
- Misuse of development or testing-oriented processors (such as `stream-preprocess/unfinal`) in production environments
