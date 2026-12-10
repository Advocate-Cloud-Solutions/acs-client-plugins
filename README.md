# ACS client plugins

Plugin marketplace from Advocate Cloud Solutions for client teams.

| Plugin | For |
|---|---|
| law-firm-call-center-director | The director of a law-firm answering service (Frontline) |

## Install

```
claude plugin marketplace add Advocate-Cloud-Solutions/acs-client-plugins
claude plugin install law-firm-call-center-director@acs-client-plugins
```

In the Claude desktop app or claude.ai, add the marketplace from the plugin browser with the same GitHub name. The repository is private: the person installing needs read access to it.

Plugins read only the connectors the person already has. They hold no keys.

## Updating

Bump `version` in the plugin's `plugin.json` and in `marketplace.json` together, merge, and users receive it on their next update.
