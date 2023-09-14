# v1.1 Instructions for the Expert Group

Dear Team and our fantastic community,

Following our phenomenal research efforts, discussions and publication from the launch of the project to achieve v1.0, we are still continuing our mission of continuous and development and therefore look to produce a minor version of v1.1 by October 1 2023.

This page is to define, explain and orchestrate a set of sprints for the project to achieve the above timeline milestone.

Thank you for your continued dedication, hard work and never ending drive.

We are OWASP.

-Ads Dawson, Version 1.1 Project Lead

<br>

## Sprint 1: Fine-tuning v1.0
**Dates: September 1 2023 to September 8 2023**

In this sprint, we will initially remediate fix typo's, grammatical errors and inconsistencies from the initial publication to ensure we have solid conformity. This will mainly be driven on the initiative of the nominated vulnerability leads to focus soley on their assigned vulnerabilities as well as the summary page. Once complete, this will be fed back to the style and design teams for curating.

Our style team ([**#team-llm-style**](https://owasp.slack.com/archives/C05N6PWC1M2)) will tasked to idealize new ways of enhancing our style and approach to the design, working closely with the design team. Similar to the above, any inconsistencies or feedback will be collected at this stage.

There are four ways you can contribute during this sprint:

* Report any criteria mentioned above in the specific vulnerability channels (**#team-llm-**`X`)
* Raise a GitHub issue against the project with the relevant vulnerability and label, identifying the problem and working the vulnerability lead to resolution
* Team up on improving an Entry
* Continue to build and enhance the [Definitions](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/wiki/Definitions) glossary within the project wiki
* Continue to build and enhance the [Educational Resources](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/wiki/Educational-Resources) within the project wiki

## Sprint 2: Call for Amendments from the Project Community
**Dates: September 9 2023 to September ~15~ 20 2023** | **EDIT** 09-13-2023 [Ads](https://github.com/GangGreenTemperTatum) (see below `Sprint 3`)

In this sprint, we will open up the current publication to scrutizing from the OWASP community as well as project leads to enhance the list, fix inconsistencies or suggest improvements.

This is mainly encouraged through raising a GitHub issue against the project with the relevant vulnerability and label, identifying the problem and working the vulnerability lead to resolution. This is also encouraged via the specific vulnerability channels (**#team-llm-**`X`).

### How to Submit Your Request for v1.1:

As per sprint two of [v1.1 phase instructions](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/wiki/v1_1-phases) (sprint 2) for the project, **only designated vulnerability entry leads** will be submitting PR's for their respective vulnerabilities and merging them to main.

**How The Project Community can Participate**

1. Submit GitHub issues against the project - [Here](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/issues) on a per-vulnerability basis (LLM1 through LLM10)
  - When submitting an issue (I.E spelling and grammar), ensure you are referring to the latest version of the entry. In this case, it will be under the `main` branch against the `v1.1` repo (being our current planned version) which the directory is listed [here](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/tree/main/1_1_vulns).
2. The GitHub issue is triaged to the associated vulnerability entry lead (see "[Core Team Members](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/wiki/Core-Team)" who will work with you on your requests, improvements and enhancements etc.
3. If this is deemed as accepted, then the vulnerability entry lead will submit a PR and merge the change(s) to the codebase for the [v1.1 entries](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/tree/main/1_1_vulns)

Anything that does not meet this deadline will be incorporate into later versions. During this phase, we will encourage and welcome any suggestions to adding or removing vulnerability entries into or from the top 10, but is out of scope for this minor version release.

There are three ways you can contribute during this sprint:

* Report any criteria mentioned above in the specific vulnerability channel(s) (**#team-llm-**`X`)
* Raise a GitHub [issue](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/wiki/Feedback#issue-tracking) against the project with the relevant vulnerability and label, identifying the problem and working the vulnerability lead to resolution
* Team up on improving an Entry

## Sprint 3: Follow-Up Feedback Tuning
**Dates: September 16 2023 to September 22 2023**

--------

### **EDIT** 09-13-2023 [Ads](https://github.com/GangGreenTemperTatum)
As per our OWASP [meeting](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/wiki/Meetings) on September 14 2023, we have decided to extend the submission period for GitHub issues to roll in from the community to facilitate additional participation. This comes at a disclaimer as it causes additional pressure and commitments to [Entry Leads](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/wiki/Core-Team). I.E if an issue is unconfirmed fix/no-fix due to being fairly recent and close to the deadline, this will be postponed to v1.2/v2.0 stage.

--------

In this short sprint, vulnerability leads will be responsible to refine and submit their PR's to the [v1_1 directory](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/tree/main/1_1_vulns) based on feedback and data sources from Sprint 2.

A `CODEOWNERS` file was [introduced](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/commit/9d088fb07cb23208e0f5be7b1cadbc87d1dd021c) to improve the accuracy of PR content. It is asked upon the vulnerability leads to team up with another lead to cross-check each other's submission before finalizing.

**Instructions for Entry Leads:**
- As per my message on Slack [here](https://owasp.slack.com/archives/C05CM6DUZ1D/p1693236782739689), please ensure to submit all commit's and PR's using a linter on your IDE. [This extension](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker) is recommended as most people use `vscode` for us to match across the board and in aid for us to fix easy low-hanging fruit such as typo's, grammatical errors for consistency and solid conformity across all vulnerability entries.

There is one main method you can contribute during this sprint:

* Work with the dedicated leads and provide support via GitHub [issues](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/wiki/Feedback#issue-tracking) or Slack channels during refinement and fine-tuning

## Sprint 4: Launching and publishing v1.1
**Dates: September 23 2023 to October 1 2023**

In this slightly longer sprint, the style and design leads will be responsible for distributing workloads in their respective teams to shift the efforts from v1_1 source code control into the publications and design documents such as the website, a new curated PDF (including an "improvements and changes" section to distinguish key differences between releases as well as the localization releases where significant changes have been made.

<br>

## Other Information

- Please follow the [#project-top10-for-llm](https://owasp.slack.com/archives/C05956H7R8R) to stay up to date with news, announcements and other information
- We encourage you to join our biweekly [meetings](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/wiki/Meetings)
- Please encourage others to join this fantastic community and the OWASP family
- Spread the word of the project, be proud!

For v1.1 and the project going forward, I also create an `.ical` link [here](https://calendar.google.com/calendar/ical/c_9eae74fd13614c3e7fe4a7189c28f40daa1c1916b9e385352aaf8b940a0094a9%40group.calendar.google.com/private-0ddc3b9c19bf2a24a92a2aef3ea4c6b7/basic.ics) for automatic calendar imports and notifications. See updated Wiki link for `Meetings` [here](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/wiki/Meetings).