# Security

This page describes how SpecSync is built and delivered with security in mind, which versions receive security fixes, how to report a security vulnerability, and the security advisories we have published.

## How SpecSync works

* **Installed software, not a service.** SpecSync is a command-line tool that runs on your own machines: developer computers, build servers, CI pipelines or containers.
* **Your data stays with you.** SpecSync connects directly to your own Azure DevOps over HTTPS. No Spec Solutions server is involved in the synchronization, and the scenarios, test cases, test results and work items it synchronizes, and the credentials it uses, are never sent to us.
* **Works without Internet access,** for example when Azure DevOps Server runs on the same secured network. If our licensing service, the usage statistics or the in-product notices cannot be reached, SpecSync continues without them.
* **Standard cryptography only:** SpecSync uses the TLS implementation of the .NET platform.
* **Signed releases:** the packages are built, signed and published by a protected release pipeline, never from a developer's computer. The code-signing key is kept in a hardware security module. See [Verifying the packages](#verifying-the-packages).

## Supported versions

We provide security updates for SpecSync for at least 3 years after the latest feature release, that is, the latest release whose changelog lists new features or improvements. Each feature release extends the support period.

| | |
| --- | --- |
| Latest feature release | v5.7.0 (8 December 2026) |
| End of the support period | December 2029 |

Security issues are fixed in new releases. With a valid subscription, or with the Free edition, you can upgrade to any new release, including feature releases, at no additional cost.

During the support period we fix security issues in the current product line, and we also maintain the previous product line with update releases:

| Product line | Security fixes |
| --- | --- |
| v5 (current) | Yes |
| v3.4 (previous) | Yes |
| Earlier versions | No; please upgrade |

Please always use the latest update release of your product line. Update releases never contain breaking changes. See [How to upgrade to a newer version of SpecSync](../important-concepts/how-to-upgrade-specsync.md).

## Reporting a vulnerability

If you think you have found a security vulnerability in SpecSync, please report it to [specsync@specsolutions.eu](mailto:specsync@specsolutions.eu). Please include:

* the SpecSync version and the platform you use,
* a description of the issue and the steps to reproduce it,
* the impact you expect it to have.

We acknowledge your report within 2 business days and keep you informed until the issue is resolved.

Please do not share the details of the issue publicly until we have released a fix. We would like to agree the publication date with you, and we aim to release a fix within 90 days of the report. If you wish, we may credit you in the advisory.

## How we inform you about security issues

When a security issue affects SpecSync, we inform the users through the following channels, depending on its severity:

* a security advisory on this page, also linked from the [changelog](../changelog.md),
* a warning displayed by SpecSync itself when it runs an affected version,
* e-mail to the contacts of our customers,
* the SpecSync Announcements newsletter,
* deprecation of the affected package versions on [nuget.org](https://www.nuget.org/packages/SpecSync.AzureDevOps), so that NuGet clients warn you.

{% hint style="info" %}
Our security notices link only to `docs.specsolutions.eu`, `www.specsolutions.eu` and the SpecSync package pages on `nuget.org`, always as full URLs. If you receive a notice about SpecSync that points you to a different site or a shortened link, please treat it as suspicious and contact us at [specsync@specsolutions.eu](mailto:specsync@specsolutions.eu).
{% endhint %}

## Verifying the packages

The SpecSync packages on nuget.org are signed, and the checksums of the direct download packages and the digests of the Docker images are published on the [Downloads](../downloads.md) page. See [Verify the downloaded packages](../installation/verifying-downloads.md) for how to check them.

## Software bill of materials (SBOM)

From v5.7, every released SpecSync package contains a Software Bill of Materials (SBOM) in [CycloneDX](https://cyclonedx.org) JSON format, in the `specsync.cdx.json` file at the root of the package. It lists all components of the package, including the transitive dependencies, and for the Linux and macOS packages also the bundled .NET runtime. The SBOM is part of the signed NuGet package, and the direct download packages (see [Downloads](../downloads.md)) contain the same file.

The official [Docker image](../installation/docker-image.md) contains the SBOM of SpecSync as `/specsync/specsync.cdx.json` and the SBOM of the operating system packages of the image as `/specsync/os.cdx.json`.

Vulnerability scanners (e.g. Trivy) can use these files. Some of the listed components might be affected by a known vulnerability that does not affect SpecSync. Each SBOM refers to our [Vulnerability Exploitability eXchange (VEX) document](https://raw.githubusercontent.com/specsolutions/specsync-security/main/vex/specsync.cdx-vex.json) that describes how known vulnerabilities of the components affect SpecSync. The VEX document and its change history are in our public [specsolutions/specsync-security](https://github.com/specsolutions/specsync-security) repository on GitHub.

## Privacy

SpecSync runs on your own machines, and the content it synchronizes and the credentials it uses are never sent to Spec Solutions. The information SpecSync sends to us, and how we process personal data, are described in the [Privacy Notice for SpecSync](https://content.specsolutions.eu/specsync/SpecSync-Privacy-Notice.pdf).

## Security advisories

There are currently no security advisories for SpecSync.
