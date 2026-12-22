# Batsy privacy policy

*Effective 22 December 2026*

Batsy is an Atlassian Forge app that runs a partner deal-registration programme on Jira Service Management. This policy explains what data Batsy handles, where it lives and who can see it.

## Where Batsy runs

Batsy runs entirely on Atlassian's Forge platform, inside the Atlassian site it is installed on. It makes no calls to servers outside Atlassian, and the app's publisher operates no servers of its own. The publisher cannot read a customer site's data.

## What Batsy stores

Batsy keeps this data in the site's Forge-hosted storage (Forge SQL):

  - Deal registrations submitted on the portal: the customer's web domain and name, an amount band, an expected close quarter and a one-line description.
  - Atlassian account IDs of the people who submit, decide or own registrations and deals, and an audit trail of decisions.
  - Programme settings, partner organisations, credit lines, and market development fund claims and budgets.
  - A working index of CRM accounts and deals, read from the site's Teamwork Graph.

## The Teamwork Graph

Batsy reads CRM data that the site's own connectors have placed in the Atlassian Teamwork Graph, and only as the signed-in agent. Batsy's optional "Batsy CRM feed" connector writes account, deal, message and agreement records to the Teamwork Graph. Those records are visible to the site's workspace under Atlassian's terms. Batsy never writes email addresses, calendar entries, meeting recordings or HR data to the graph, and removes email addresses from free-text fields before writing them.

## What partners see

Portal customers (partners) never read the Teamwork Graph. They receive one of a fixed set of answers and never see an account executive, a deal stage or amount, another partner, or the date of another partner's registration.

## Sharing

Batsy does not sell, share or transfer data to anyone. No data leaves Atlassian's platform. An optional CRM push endpoint only accepts data sent into the site; it sends nothing out.

## Retention and deletion

Data stays in the site's Forge storage while Batsy is installed. When Batsy is uninstalled, Atlassian deletes the app's stored data under the Forge platform's data-retention rules. Records that the connector wrote to the Teamwork Graph follow the site's connector settings and can be removed by disconnecting the connector.

## Your rights

Site administrators control who can use Batsy and can export or delete its data at any time by uninstalling the app. Individuals can ask their site administrator about data that relates to them.

## Contact

For questions about this policy, use the support contact shown on Batsy's installation page.
