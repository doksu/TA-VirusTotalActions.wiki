# TA-VirusTotalActions

VirusTotal Workflow Actions technology add-on (TA) for Splunk

This app provides VirusTotal Workflow Actions for Splunk.

---

### OVERVIEW

- Release notes
- Support and resources

### INSTALLATION AND CONFIGURATION

- Requirements
- Installation
- Configuration

---

### OVERVIEW

#### Release notes

##### About this release

Version 0.1.x of TA-VirusTotalActions is compatible with:

| Splunk Enterprise versions | 6.3+ |
| --- | --- |
| Platforms | Platform independent |
| Vendor Products | VirusTotal |
| Lookup file changes | None |

##### Fixed issues

Version 0.1.1 of TA-VirusTotalActions fixes the following issues:

- First release

##### Known issues

- None

#### Support and resources

Please post questions at <https://answers.splunk.com>, however this app is provided as is with no warranty, implied or otherwise; please see the LICENSE document for more information. Feedback about possible improvements and good news stories of how this app has helped your organisation are most welcome.

## INSTALLATION AND CONFIGURATION

### Requirements

#### Hardware requirements

- None

#### Software requirements

To function properly, TA-VirusTotalActions requires the following software:

- Splunk Enterprise 6.3+

### Installation

This is a very simple app that only provides workflow actions. In this way, it need only be installed on search heads and has no index-time configurations.

### Configuration

No configuration is required. If using non-CIM compliant fields names you may like to create a local workflow_actions.conf file overriding the 'fields' with those being used in your organisation.