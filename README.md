<p align="center">
  <img
    src="assets/banner.jpg"
    alt="SummaryToJiraComment — a scholarly Cuban tree frog clerk at a desk with a MediaWiki folio, diff-link parchment, and Jira comment press, framed with WikiTeq, MediaWiki, and Jira logos and a SummaryToJiraComment title plaque"
    width="100%"
  >
</p>

# SummaryToJiraComment

This extension comments on Jira tasks when they are mentioned in an edit
summary, adding a link to the relevant edit on your wiki.

## How it works

The extension hooks into MediaWiki's `PageSaveComplete` event, so it runs on
every page save. It scans the edit summary for Jira issue keys matching this
pattern:

```
\b([A-Z][A-Z0-9]*-[0-9]+)\b
```

That is: a project key of uppercase letters and digits starting with a
letter, a hyphen, and a number — for example `PROJ-123`.

For **each** key found, the extension posts one comment on that issue. The
comment contains the edited page's title, a link to the diff of the edit,
and the username of the editor:

```
Title: <page title>
Diff: <full URL of the edit's diff>
Author: <username>
```

Example: saving a page with the edit summary
`PROJ-123: Update the installation steps` posts the comment above on issue
`PROJ-123`, with the title, diff link and author of that save.

Before posting, the extension looks up the target issue's project type (see
[Service Desk vs. regular Jira issues](#service-desk-vs-regular-jira-issues)).
If the project type cannot be determined, no comment is posted.

### Known behaviour and limits

- The hook runs on **every** page save, in every namespace. There is no
  filtering of minor edits, bot edits or specific namespaces.
- Keys are **not deduplicated**: if the same key appears twice in one edit
  summary, the comment is posted twice.
- Each key costs one Jira API lookup (to determine the project type) before
  the comment is posted, so summaries mentioning many keys generate several
  API calls per save.
- A key that matches the pattern but does not resolve to an accessible issue
  results in no comment (the project type lookup fails, and the extension
  fails closed).

## Requirements

- MediaWiki 1.43 or later (see `extension.json`)
- A Jira Cloud instance and a Jira account whose API token the extension can
  use to look up issues and add comments

## Set up

1. Get a Jira API token for the account the extension will act as:
   https://support.atlassian.com/atlassian-account/docs/manage-api-tokens-for-your-atlassian-account/

2. Install the extension

	```bash
	cd extensions
	git clone https://github.com/WikiTeq/mediawiki-extensions-SummaryToJiraComment SummaryToJiraComment
	```

3. Add the following to your LocalSettings.php

	```php
	wfLoadExtension( 'SummaryToJiraComment' );
	$wgSummaryToJiraCommentInstance = '<your instance>'; // host only, e.g. example.atlassian.net — no https:// prefix
	$wgSummaryToJiraCommentToken = '<your token>';
	$wgSummaryToJiraCommentEmail = '<your email>';
	```

### Configuration

| Variable | Meaning |
| --- | --- |
| `$wgSummaryToJiraCommentInstance` | Hostname of your Jira instance, without a scheme — the extension always builds `https://` URLs from it. |
| `$wgSummaryToJiraCommentToken` | API token of the Jira account the extension acts as. |
| `$wgSummaryToJiraCommentEmail` | Email address of that same Jira account; the token and email are sent together as HTTP Basic authentication. |

The configured Jira user must have **Add Comments** permission on every
project you want comments posted to — see the Service Desk section below for
the additional requirement on Service Desk projects.

**Keep the token out of version control.** Instead of writing the token
directly into LocalSettings.php, supply it through the environment, for
example:

```php
$wgSummaryToJiraCommentToken = getenv( 'SUMMARY_TO_JIRA_COMMENT_TOKEN' );
```

## Service Desk vs. regular Jira issues

Before posting a comment, the extension looks up the target issue's project
type:

- **Service Desk (JSM) issues** — the comment is posted as an **internal-only**
  comment via the Jira Service Management request API (`public: false`). It is
  not visible to the customer on the Service Desk portal.
- **Regular (non-Service-Desk) issues** — the comment is posted as a normal
  public comment via the standard Jira REST API, same as before.
- **Undetermined project type** (API error, permissions issue, unexpected
  response shape) — no comment is posted at all. The extension fails closed
  toward privacy: it will never post a public comment when it can't confirm
  the issue isn't a Service Desk request.

No extra configuration is required — detection uses the same
`$wgSummaryToJiraCommentInstance` / `$wgSummaryToJiraCommentToken` /
`$wgSummaryToJiraCommentEmail` credentials as the rest of the extension. The
configured Jira user must have **Add Comments** permission on the target
project, and for Service Desk projects specifically, must be a JSM **agent**
on that project — customers/portal-only users cannot create internal
comments via this API.

## Troubleshooting

If a comment you expected does not appear on the Jira issue:

1. Check the edit summary actually contains a key matching the pattern
   described under [How it works](#how-it-works).
2. Check the extension's log. Failures — exceptions, and Jira API responses
   with a non-2xx status — are written to the `SummaryToJiraComment` debug
   log group. Route it to a file in LocalSettings.php to inspect it:

	```php
	$wgDebugLogGroups['SummaryToJiraComment'] = '/path/to/summarytojiracomment.log';
	```

3. Check the configured Jira user can see the issue and has **Add
   Comments** permission on its project (and is a JSM agent, for Service
   Desk projects). If the project type lookup cannot succeed, the extension
   posts nothing by design.

## Development

Tests live under `tests/phpunit/` (unit and integration suites) and run as
part of the standard MediaWiki PHPUnit setup. CI is defined in
`.github/workflows/ci.yml`.

---

## Trademark disclaimer

- **MediaWiki** is a trademark of the Wikimedia Foundation.
- **Jira** is a registered trademark of Atlassian.

This project is an independent open-source tool and is not affiliated with, sponsored by, or endorsed by Atlassian or the Wikimedia Foundation.
