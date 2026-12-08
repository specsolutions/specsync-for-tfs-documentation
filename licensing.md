# Licensing

SpecSync provides different licensing options including a free usage for smaller projects. For details and pricing, please check the [available plans](http://speclink.me/specsyncplans).

Please send your questions or license inquiries to [specsync@specsolutions.eu](mailto:specsync@specsolutions.eu).

## License files and license keys

SpecSync licenses can be provided in two formats: as a license file or as a license key.

### License files

License files are digitally signed text files that contain license information. SpecSync tries to find the license file in the project folder (where the `specsync.json` configuration file is located). Since the license files are project or enterprise specific, these can be safely checked in to the source control.

The location of the license file (absolute or relative to the project folder) can be specified with the `--license` option of the [synchronization tool](reference/command-line-reference/) or in the `toolSettings/licensePath` setting of the [configuration file](reference/configuration/configuration-toolsettings.md) if necessary. You can also consider to configure the license path in the [user-specific configuration file](features/general-features/hierarchical-configuration-files.md#user-specific-configuration-files).

{% hint style="info" %}
The SpecSync license files are digitally signed text files. You can open them with a text editor (e.g. Notepad) to check the expiry date, the edition and other details.
{% endhint %}

### License keys

As an alternative to license files, SpecSync supports license keys. A license key is a text string that can be specified directly in the configuration file or provided via command line option or environment variable. This approach is particularly useful for secure environments such as CI/CD pipelines where you don't want to store license files.

{% hint style="warning" %}
This feature is available with SpecSync v5 or above. 
{% endhint %}

The license key can be specified in the following ways:

* In the `toolSettings/license` configuration setting of the [configuration file](reference/configuration/configuration-toolsettings.md) or the [user-specific configuration file](features/general-features/hierarchical-configuration-files.md#user-specific-configuration-files)
* With the `--license` command line option of the [synchronization tool](reference/command-line-reference/)
* Via the `SPECSYNC_LICENSE_KEY` environment variable (SpecSync automatically loads the license key from this variable)
* In the `toolSettings/license` configuration setting by loading from an custom environment variable using the `{env:ENV_VAR}` syntax

You can convert an existing license file to a license key using the `specsync upgrade` command, or you can request your license key by contacting [support](contact/specsync-support.md). The license files issued after 12th December 2025 also contain the license key (open the file in a text editor).

## License expiration

SpecSync displays the expiration date of the license and the support code at the beginning of every command. You can also check them, together with the license ID, with the `specsync info` command.

* **30 days before the expiration date**, SpecSync displays a warning that the license is expiring soon.
* **In the first 5 days after the expiration date (grace period)**, SpecSync can still be used, but it displays an error that the license has expired.
* **After the grace period**, SpecSync stops working with the expired license.

If the renewal of your license is delayed, you can use the [temporary license extension](#temporary-license-extension) to continue using SpecSync for 30 days after the expiration date.

### Temporary license extension

{% hint style="warning" %}
This feature is available with SpecSync v5.7 or above.
{% endhint %}

The temporary license extension allows you to use an expired Standard or Enterprise license for 30 days after its expiration date, while the renewal of the license is pending. It does not require any action from Spec Solutions, but you have to accept the temporary license extension terms for the specific license.

To use the temporary license extension, set the `toolSettings/acceptTemporaryExtensionTermsFor` setting in the [configuration file](reference/configuration/configuration-toolsettings.md) or in the [user-specific configuration file](features/general-features/hierarchical-configuration-files.md#user-specific-configuration-files) to the license ID of the expired license. The setting can also be loaded from an environment variable using the `{env:ENV_VAR}` syntax.

```javascript
{
  ...
  "toolSettings": {
    "acceptTemporaryExtensionTermsFor": "01234567-89ab-cdef-0123-456789abcdef"
  },
  ...
}
```

The license ID is displayed in the output of the `specsync info` command (`License ID: ...`) and in the license expired message, which also shows the exact setting to add.

{% hint style="info" %}
The license ID is different from the support code. The support code stays the same when the license is renewed, but the license ID changes, so the acceptance of the terms only applies to the specified license.
{% endhint %}

* The temporary extension period ends 30 days after the original expiration date of the license, regardless of when the setting was added. It can be used only once for a license and there is no further grace period after it.
* While SpecSync is running in the temporary extension period, it displays a warning on every run.
* The temporary extension is only available for Standard and Enterprise licenses.
* Once the renewed license is configured, SpecSync displays a warning that the setting refers to a different license. You can remove the setting then.

By setting `toolSettings/acceptTemporaryExtensionTermsFor`, you accept the [temporary license extension terms](#temporary-license-extension-terms) for the specified license.

## Limitations of the Free Edition

* Maximum 30 scenarios can be synchronized
* Enterprise features cannot be used

{% hint style="info" %}
Scenario Outlines count as one scenario.
{% endhint %}

## Limitations of the Standard Edition

* Maximum 300 scenarios can be synchronized
* Enterprise features cannot be used

{% hint style="info" %}
Scenario Outlines count as one scenario.
{% endhint %}

## Enterprise features

* Two-way synchronization \(using the *pull* command\). See [Two-way synchronization](features/pull-features/two-way-synchronization.md) for details.
* Re-linking scenarios to new Test Cases \(using the *re-link* command\). See [Re-link scenarios to new Test Cases](features/common-synchronization-features/re-link-scenarios.md) 
* All [customization features](features/customizations.md)

## Enterprise support

The Service Level Agreement (SLA) for the support services for SpecSync for Azure DevOps Enterprise license holders can be downloaded from [here](https://content.specsolutions.eu/specsync/SpecSync-Enterprise-Support-SLA.pdf).

## EULA

The End User License Agreement (EULA) can be downloaded [here](https://content.specsolutions.eu/specsync/EULA-SpecSync.pdf).

SpecSync for Azure DevOps uses 3rd party software libraries, please find their licenses at [http://speclink.me/specsync3rdpartylic](http://speclink.me/specsync3rdpartylic).

## Terms and conditions

For customers purchasing a SpecSync subscription from Spec Solutions the generic terms and conditions of the subscription can be found [here](https://content.specsolutions.eu/specsync/SpecSync-Terms-and-Conditions.pdf).

Accepted price quotes, orders or invoice details might override the generic terms and conditions for commercial terms.

## Temporary license extension terms

The terms of the [temporary license extension](#temporary-license-extension), which you accept with the `toolSettings/acceptTemporaryExtensionTermsFor` setting, can be downloaded [here](https://content.specsolutions.eu/specsync/SpecSync-Temporary-License-Extension-Terms.pdf).

## Privacy notice

How SpecSync and our licensing, ordering and support services process personal data, including the information SpecSync sends for the verification of the subscription usage and the optional usage statistics, is described in the [Privacy Notice for SpecSync](https://content.specsolutions.eu/specsync/SpecSync-Privacy-Notice.pdf).
