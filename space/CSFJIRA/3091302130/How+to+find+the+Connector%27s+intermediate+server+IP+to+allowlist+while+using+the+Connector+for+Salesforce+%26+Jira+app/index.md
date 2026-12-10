# How to find the Connector's intermediate server IP to allowlist while using the Connector for Salesforce & Jira app

When utilizing the Connector for Salesforce & Jira Cloud, we employ an intermediary server as the Remote Site in Salesforce.

Depending on your data residency, you need to add a US or EU Jira instance:

- **US:** <https://sfjc.integration.appfire.app/>
- **EU:** [https://eu-sfjc.integration.appfire.app](https://eu-sfjc.integration.appfire.app/)

## IP allowlist

To comply with security policies, it can be necessary to allowlist the intermediary server to establish a successful connection between Jira and Salesforce. The connector uses static public IP addresses, so you only need to allowlist the address that matches your data residency:

| Data residency | Intermediary server | Public IP |
| --- | --- | --- |
| US (us-west-2, Oregon) | `sfjc.integration.appfire.app` | `35.160.160.112/32` |
| EU (eu-central-1, Frankfurt) | `eu-sfjc.integration.appfire.app` | `18.199.47.26/32` |

If your organization uses both the US and EU instances, allowlist both addresses.