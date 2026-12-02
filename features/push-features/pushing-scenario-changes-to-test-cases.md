# Pushing scenario changes to Test Cases

SpecSync can synchronize scenarios and scenario execution results with Azure DevOps Test Cases. The most commonly used command to achieve this is to upload (push) the scenario changes to Test Cases that is provided using the SpecSync [`push` command](../../reference/command-line-reference/push-command.md).

The SpecSync push command processed all scenarios in the [local feature set](../../important-concepts/how-to-define-the-local-feature-set-to-be-synchronized.md) (e.g. the `features` folder of your project), detects if there were any change since the last synchronization and updates the Test Case if necessary.

You can find all available command line options for the push command in the [push command line reference](../../reference/command-line-reference/push-command.md). The configuration options related to push are in the [synchronization](../../reference/configuration/configuration-synchronization/) section of the configuration file.

The connection between the scenario and the Test Case in Azure DevOps is established with a *test case link tag*. By default the link tag uses the format `@tc:1234`, but both the `tc` prefix and the separator `:` can be configured (with `synchronization/tagPrefixSeparators` and `synchronization/linkLabelSeparator`), so you can also have test case links that use different format, e.g. `@TestCase=1234`. In the documentation we use the default test case link tag format.

Depending on the changes of the scenario, the push command performs different actions in Azure DevOps as the following table shows.

| Changes | Actions |
| ------- | ------- |
| The scenario is new (not yet linked to a Test Case) | A new Test Case work item is created and the scenario is tagged with a link tag (e.g. `@tc:1234`) to document the ID of the created Test Case. |
| The scenario is linked and up-to-date with the Test Case | No action is taken |
| The scenario has been changed since the last synchronization | The Test Case is updated with the changes. (No change in the feature file.) |
| The scenario has been synchronized, but since the last synchronization the Test Case has been updated. | <p>The push command by default overwrites the changes of the Test Case fields that are maintained by SpecSync (e.g. title, steps, tags). The changes in other fields (e.g. description) are not changed.</p><p>A different conflict handling method can also be configured. See [Synchronization conflict resolution](../common-synchronization-features/synchronization-conflict-resolution.md) for details.</p><p>In case you would like to preserve the changes of the fields maintained by SpecSync, you have to use the <a href="../pull-features/two-way-synchronization.md">pull command</a> first.</p> |
| The scenario has been removed | SpecSync does not delete the related Test Case. If SpecSync is configured with a *remote scope* (recommended), the Test Case will be tagged with `specsync:removed`. You can review the Test Cases of this tag and delete them manually. (The tag is removed from the Test Case if the scenario is restored.) For details on how to specify the remote scope and how does SpecSync detects hand processes removed local test cases, please check the [Remote scope](../common-synchronization-features/remote-scope.md) documentation. |

{% hint style="info" %}
The SpecSync push command needs to modify the feature file when a new scenario is synchronized. The feature file change has to be preserved in the source control (commit & push), otherwise when other users perform a push, Test Case duplicates will be created.

When performing the push on a build pipeline, or in any other cases where local changes cannot be preserved, the push command has to be invoked with the `--disableLocalChanges` switch. More information about using SpecSync in build pipelines can be found in the [Use SpecSync from build or release pipeline](../../important-concepts/synchronizing-test-cases-from-build.md) guide.
{% endhint %}

{% hint style="info" %}
You can perform the push operation with the `--linkOnly` flag so that it only links new scenarios and does not update existing Test Cases.
{% endhint %}

{% hint style="info" %}
SpecSync operations, including the push command supports "dry-run" mode using the `--dryRun` command line option. In dry-run mode, no change is made neither to Azure DevOps nor to the feature files, so you can test the impact of an operation without making an actual change.
{% endhint %}

## How SpecSync detects changes <a href="change-detection" id="change-detection"></a>

To decide whether a linked Test Case has to be updated, SpecSync uses a hash-based change detection. Whenever SpecSync saves a Test Case, it calculates a hash value of the local test case (e.g. the scenario) and stores it with the Test Case in Azure DevOps. On the next push, SpecSync calculates the hash of the local test case again and compares it with the stored hash. The main flow of the decision is the following:

* If the hash values match and the last change of the Test Case was made by SpecSync, the Test Case is considered to be **up-to-date** and no further checks are needed.
* If the hash values differ (the local test case has changed) or the Test Case has been modified in Azure DevOps since the last synchronization, SpecSync continues with the update. During the update SpecSync compares the individual Test Case fields with the values calculated from the local test case and only modifies the fields that are different. If none of the fields are different, the Test Case remains up-to-date.

The actual up-to-date check is a bit more complex than this, because SpecSync also performs additional checks to handle special situations (e.g. when the local test case has been reverted to an earlier version), but the main principle is the same.

### What changes are considered

Only the local test cases that are within the [local feature set](../../important-concepts/how-to-define-the-local-feature-set-to-be-synchronized.md) (configured with the `condition`, `folder` and `sourceFiles` settings of the `local` configuration section) and that are not excluded with the `--filter` or `--sourceFileFilter` [command line options](../../reference/command-line-reference/push-command.md) are processed. See [Filters and scopes](../../important-concepts/filters-and-scopes.md) for details.

For a single Test Case, SpecSync only considers the fields that are managed by SpecSync, i.e. the fields listed in the [Test Case fields updated by the push command](#test-case-fields-updated-by-the-push-command) section, the fields configured with the [Update Test Case fields](update-test-case-fields.md) feature (`synchronization/fieldUpdates`) and the fields controlled by other synchronization settings (e.g. the automation fields when [Mark Test Cases as Automated](mark-test-cases-as-automated.md) is enabled). If a Test Case field that is not managed by SpecSync is changed (e.g. the description, when it is not configured with `fieldUpdates`), the Test Case is still considered to be up-to-date.

### Forcing the update with `--force`

The `--force` option of the [push command](../../reference/command-line-reference/push-command.md) overrides the hash-based decision and makes SpecSync perform the field-level comparison for all Test Cases in scope, even if no change was detected. Since the field-level comparison is still in place, the Test Cases that have no field-level differences remain up-to-date even with `--force`.

The `--force` option is not needed for the regular usage of SpecSync. There are a few configuration changes that SpecSync cannot detect automatically (e.g. changing the `condition` setting of the [automation configuration](../../reference/configuration/configuration-synchronization/configuration-synchronization-automation.md)). In these cases, the documentation of the setting indicates that the push command has to be invoked **once** with the `--force` option to apply the change to the existing Test Cases.

{% hint style="warning" %}
Using the `--force` option by default (e.g. in a pipeline) is not recommended. Azure DevOps might transform the values of some fields when they are saved (e.g. the Test Case steps are stored as HTML that is slightly reformatted by Azure DevOps). SpecSync can compensate for most of these transformations, but in rare cases the field-level comparison may detect a difference that is not a real change. Without `--force`, the hash-based change detection prevents unnecessary updates, but with `--force` such Test Cases might be updated in every synchronization.

If you experience that some changes are not synchronized without using `--force`, please [contact support](../../contact/specsync-support.md) instead.
{% endhint %}

### Checking the change detection result

When the push command is invoked with the `--verbose` (`-v`) [command line option](../../reference/command-line-reference/README.md#common-command-line-options), SpecSync displays the reason of the change detection decision for each local test case. For example, when running with `--force` the output might look like this:

```text
  Add two simple numbers; Features\Addition.feature => #748322
# Force update: The remote Test Case was not changed, and the local test case was not changed
  Test Case #748322 up-to-date.
```

This means that based on the hash no change was detected on either side, but the update was forced. As the Test Case finally remained up-to-date, all the fields managed by SpecSync were equal to the values calculated from the scenario.

If you suspect an issue with the change detection, please [contact support](../../contact/specsync-support.md). The support team can help you to diagnose the problem with additional diagnostic tools.

## Test Case fields updated by the push command

The push command updates certain fields of the linked Azure DevOps Test Case to represent the scenario changes as the following table shows.

| Updated Test Case field | Updated with |
| ----------------------- | ------------ |
| Title | Updated based on the scenario name. By default it is set to `Scenario: <scenario-name>` or `Scenario Outline: <scenario-outline-name>`. The _Scenario_ and _Scenario Outline_ prefixes can be skipped, see [Configuring the format of the synchronized test cases](configuring-the-format-of-the-synchronized-test-cases.md). For special situations the synchronization of the Test Case title can be omitted, see [Customization: Do not synchronize title](customization-do-not-synchronize-title.md). |
| Steps | <p>Updated based on the scenario steps. By default each scenario step is represented by a Test Case step, but the synchronization can be configured to use the <em>Expected Result</em> field of the Test Case step for the <em>Then</em> steps. About this and other step-related formatting option can be configured, see <a href="configuring-the-format-of-the-synchronized-test-cases.md">Configuring the format of the synchronized test cases</a> for details.</p><p>By default all Test Case steps are overwritten by the scenario steps, but you can configure SpecSync to keep certain Test Case steps based on a prefix. See details in <a href="customization-ignoring-marked-test-case-steps.md">Customization: Ignoring marked Test Case steps</a>.</p> |
| Tags | <p>Updated based on the scenario tags. (The tags placed on the feature block are also replicated in the Test Case.)</p><p>The tag synchronization can be customized with <a href="customization-mapping-tags.md">Customization: Mapping tags</a> and <a href="customization-ignoring-test-case-tags.md">Customization: Ignoring Test Case Tags</a>.</p> |
| Parameter values | The scenario outlines are synchronized to parametrized Test Cases. The values provided in the scenario outline _Examples_ block are saved as parameter values. Multiple examples blocks are merged into one Test Case parameter value table. See [Synchronizing Scenario Outlines](synchronizing-scenario-outlines.md) for details. |
| Links | The manually edited Test Case links are never removed by SpecSync, but you can configure SpecSync to detect scenario tags that refer to an Azure DevOps work item (e.g. `@bug:1234`) and create Test Case links from them. See [Linking Work Items using tags](../common-synchronization-features/linking-work-items-with-tags.md) for details. |
| State | By default the push command does not change the value of the State field, but you can configure it to reset the state to a specific value (e.g. `Design`) whenever the Test Case is changed. See [Setting Test Case State on change](setting-test-case-state-on-change.md) for details. |
| Area and Iteration | By default the push command does not change the value of the Area and the Iterations fields, but you can configure it initialize these fields with a configured value (e.g. `MyProject\Team1`) when the Test Case is initially created. See [Add new Test Cases to an Area or an Iteration](add-new-test-cases-to-an-area-or-an-iteration.md) for details. |
| Automation Status | By default the push command creates the Test Cases as `Not Automated`. To be able to synchronize automated Test Cases (for all or for selected scenarios), you can configure SpecSync for this. See [Mark Test Cases as Automated](mark-test-cases-as-automated.md) for details. |
| Associated Automation | For MsTest-based SpecFlow or Reqnroll scenarios, SpecSync can also configure the _Associated Automation_ field with the test method generated by SpecFlow or Reqnroll for the scenario. This can be used for [Test-suite based execution](../test-result-publishing-features/support-for-azure-devops-test-plan-test-suite-based-test-execution.md). In order to publish scenario execution results, you can also consider the SpecSync [Test result publishing features](../test-result-publishing-features/) that provide a more flexible solution. |
| Attachments | The manually uploaded Test Case attachments are never removed by SpecSync, but you can configure SpecSync to detect scenario tags that refer to attached file and upload Test Case attachments from them. See [Attach files to Test Cases using tags](attach-files.md) for details. |


## Include synchronized Test Cases to Test Case hierarchies

SpecSync can also help you to organize the remote Test Cases into hierarchical structures. In Azure DevOps that means that it can create and maintain Test Suite hierarchies and include the Test Cases to these Test Suites according to the configured rules. The test results can also be published to such a synchronized hierarchy.

For details on how to include Test Cases to hierarchies, please check the [Synchronizing Test Case hierarchies using Test Suites](../common-synchronization-features/synchronizing-test-case-hierarchies.md) feature documentation.

The synchronized Test Cases can also be added to various Test Suites manually or by defining query-based or requirement-based suites in Azure DevOps.
