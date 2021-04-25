Welcome to the splunk-appinspect-pipeline wiki!

## Introduction:

This simple collection of tools and howto for Splunk Appinspect are provided to help integration Splunk Appinspect unit testing and quality checks in your own CI/CD workflow.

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





