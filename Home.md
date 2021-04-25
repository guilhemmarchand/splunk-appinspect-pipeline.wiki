Welcome to the splunk-appinspect-pipeline wiki!

## Introduction:

This simple collection of tools and tutorial for Splunk Appinspect are provided to ease the integration of Splunk Appinspect unit testing and quality checks in your own CI/CD workflow for private Splunk application development.

### In a nutshell:

- The script "appinspect_vetting.sh" is a shell wrapper you can call to handle the Appinspect execution, and bypass some annoying limitations of Appinspect (more explanations to come)

- The script has very few requirements: bash, curl, jq

- We use Appinspect API rather than Appinspect CLI, the API is more powerful and a better choice in term of design

- You need to have Splunk.com credentials to login to the Splunk Appinspect API and get a token we use for the time of the execution

### Purpose:

The purpose of this tooling is to provide an easy and valuable wrapper layer to Appinspect API, to integrate Appinspect automatically in a CI/CD workflow (with Jenkins, CircleCI and so forth) and perform unit testing and quality against customer's private Splunk application developments.

## Appinspect:

### Main links for reference:

- https://dev.splunk.com/enterprise/docs/developapps/testvalidate/appinspect/
- https://dev.splunk.com/enterprise/docs/reference/appinspecttagreference/
- https://dev.splunk.com/enterprise/docs/reference/splunkappinspectcheck/

### Appinspect limitations:

Appinspect is great and powerful, thus integrating it in a custom CI/CD pipeline for private Splunk applications has some caveheats.

Essentially, the big limitation for private apps unit testing relies on the fact that you cannot ignore a single check, or a list of checks, that do not necessary make sense in the context of private applicatons.

Instead, To avoid failures, Appinspect requires to ignore the full set of checks (tags), which simply defeats most of its purpose.


## Usage

### Script: appinspect_vetting.sh

This is a tiny but powerful interface to Appinspect API which makes your life much easier, and allows you to ignore specific checks which would fail a normal Appinspect run, the usage is:

```
--username=<splunk_base_login> --password=<splunk_base_password> --app=<tgz_app_archive> --included_tags=<appinspect_included_tags> --excluded_tags=<appinspect_excluded_tags> --excluded_checks=<appinspect_excluded_checks>
```

_Arguments:_

- username:

This is your Splunk.com username to login to the Appinspect API, this argument is mandatory.

- password:

The password in clear text, do not worry about submitting your password in clear text at this stage, your CI/CD favourite too will easily takes in charge to obfuscate its value. (the purpose of this script is to be called automatically by your CI/CD)

This argument is mandatory.

- app:

The tgz archive path containing the Splunk application to be submitted, this argument is mandatory.

- included_tags:

The list of tags to be used (csv list), refer to: https://dev.splunk.com/enterprise/docs/reference/appinspecttagreference
A valid choice can be `splunk_appinspect` given that this script can handle custom list of checks to be ignored if these are failing.

This argument is mandatory.

- excluded_tags:

The list of tags to be ignored (csv list).
A valid choice can be `manual`.

This argument is optional.

- excluded_checks:

A list of checks that will be ignored if failures happen (csv list of checks), add any check you want to ignore if failing.

For instance, if you application needs to be defining indexes, you can use check_indexes_conf_does_not_exist to ignore this check result automatically.

- html_report_out:

The output file path for the HTML report, this artefact will be made available within your CI/CD tool for review and investigation purposes.

## Exit codes:

The exist code is very important, this is basically what will determinse if your pipeline is failing or not, the result of your unit testing, when the conditions are met and all went well, the script returns an exit 0 which your CI/CD interprets as a successful build.

_Other exit codes will be returned as follows:_

```
# exit 0: Appinspect is successful, failures were not reported or reported failures are excluded
# exit 100: bad parameters
# exit 1: tgz app archive not found or empty
# exit 2: Appinspect API login failed
# exit 3: Appinspect API upload has failed or timed out
# exit 4: Appinspect reported failures, which failures are not excluded checks
# exit 5: Appinspect status is unknown, likely something unexpected happened
```

## Integration example: CircleCI

Consider the following example I am using myself for [trackMe](https://splunkbase.splunk.com/app/4621):

- When a commit is made in GitHub, CircleCI runs Appinspect automatically calling the appinspect_vetting.sh
- Because this app requires the declaration of indexes (due to the usage of collect/mcollect), a normal Appinspect would fail systematically
- In addition, I have to handle the authentication, submitting the app, polling the status, inspecting the status and polling the report, all complex steps that need to be automated















