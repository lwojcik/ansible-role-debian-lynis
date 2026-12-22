# lwojcik.debian_lynis

[![CircleCI](https://dl.circleci.com/status-badge/img/circleci/V1dwBRtheV4cbV1fcyMadH/AE88FR2BukHX676GabC33L/tree/main.svg?style=shield)](https://dl.circleci.com/status-badge/redirect/circleci/V1dwBRtheV4cbV1fcyMadH/AE88FR2BukHX676GabC33L/tree/main)

Debian already audits your system every day with [Lynis](https://cisofy.com/lynis/), but tells nobody. This role sends you the results.

Supported and tested: Debian 13 (trixie), ansible-core 2.21 or newer.

## Install

In `requirements.yml`:

```yaml
roles:
  - name: lwojcik.debian_lynis
    version: v0.1.0
```

Then `ansible-galaxy install -r requirements.yml`.

## Use

Run it with `become: true`.

```yaml
- hosts: servers
  become: true
  tasks:
    - ansible.builtin.include_role:
        name: lwojcik.debian_lynis
      vars:
        lynis_alert_command: /usr/bin/mail
    - ansible.builtin.include_role:
        name: lwojcik.debian_lynis
        tasks_from: skip
      vars:
        lynis_skip_name: hosted
        lynis_skip_tests:
          - "# The provider's console bypasses a boot loader password."
          - BOOT-5122
```

| Entry point | What it does                                                                                     |
| ----------- | ------------------------------------------------------------------------------------------------ |
| `main`      | Installs Lynis, and sets the schedule and notifications of Debian's audit.                       |
| `skip`      | Ignores named lists of findings. Other playbooks can add their own, next to what causes them.    |
| `audit`     | Runs an audit now and prints the score, the warnings and the suggestions you have not been sent. |

To keep every list in one place, such as your group variables, give them all to one call with `lynis_skips`:

```yaml
lynis_skips:
  hosted:
    - "# The provider's console bypasses a boot loader password."
    - BOOT-5122
  # An empty list removes a list that is no longer wanted.
  old_app: []
```

## Variables

| Variable                  | Default | Used by | What it does                                                                                                                                                                                                |
| ------------------------- | ------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `lynis_enabled`           | `true`  | all     | Set to `false` for servers that should not have Lynis. The role then does nothing on them.                                                                                                                  |
| `lynis_audit_calendar`    | `""`    | `main`  | When the audit runs, as a [systemd calendar expression](https://www.freedesktop.org/software/systemd/man/latest/systemd.time.html#Calendar%20Events) such as `weekly`. Empty keeps Debian's daily schedule. |
| `lynis_alert_command`     | `""`    | `main`  | Command that gets the findings, such as `/usr/bin/mail`. Empty sends nothing.                                                                                                                               |
| `lynis_alert_repeat`      | `false` | `main`  | `false` sends each finding once. `true` sends all current findings after every audit.                                                                                                                       |
| `lynis_alert_suggestions` | `true`  | `main`  | `false` sends warnings only, not suggestions.                                                                                                                                                               |
| `lynis_skip_name`         | `""`    | `skip`  | Names a list, so it can be replaced or removed later. Letters, digits, `_` and `-`.                                                                                                                         |
| `lynis_skip_tests`        | `[]`    | `skip`  | Test IDs to ignore; items starting with `#` are comments. `[]` removes the list.                                                                                                                            |
| `lynis_skips`             | `{}`    | `skip`  | Several lists at once, each name with its tests, such as `{hosted: [BOOT-5122]}`. Give this, `lynis_skip_name`, or both.                                                                                    |

## Notifications

After each of Debian's audits, the findings are passed to `lynis_alert_command`, called like `mail`:

```
<command> -s <subject> root      (findings on stdin)
```

- By default each finding is sent once, so the first message lists everything and after that you only hear about changes. One that disappears and comes back is sent again.
- If there is nothing to send, there is no message.
- The notice that the Lynis release is old is left out, because apt updates Debian's package.

To read about a finding: `sudo lynis show details BOOT-5122`. An audit that fails sends nothing and shows up in `systemctl --failed`.

## License

MIT
