## 📡 Syslog Recent Alerts Sensor and Dashboard Card for QNAP NAS

This setup helps visualize critical syslog messages directly on your Home Assistant dashboard. It highlights important events from `syslog_receiver`, helping you detect issues like disk failures, login attempts, or service restarts from devices like your NAS. In my case, it is fit for QNAP TS-410 which is a quite old NAS.

---

### 🧠 What It Does

* **Parses incoming syslog events** (via the `syslog_receiver` integration).
* Supports multiple log types:

  * `event log`: shows user, IP, and message content
  * `conn log`: shows connection type, accessed resource, and result (e.g., login fail)
* Stores the **5 most recent alerts** with severity levels 0–7 (Critical to Debug).
* Creates a **template sensor** with the latest state and a `log` attribute list.
* Displays messages in a **Markdown dashboard card** with icons and color codes per severity.

---

### 📁 Files Involved

1. **Template Sensor File**

   * Path: `/config/templates/syslog_receiver.yaml`
   * Trigger-based template updates on each syslog event.

2. **Dashboard Markdown Card**

   * Visual display of recent syslog events.
   * Color-coded by severity, formatted for clarity.

---

### 📊 Example Output

Each entry in the UI may look like:

```
🟧Warn [s3] Aug 01 10:14:46 admin @10.10.10.10: [Notification] System failed to send a test email...
```

![Syslog Dashboard Screenshot](https://github.com/zollak/yourrepo/wiki/images/syslog_dashboard_mobile.png)


**Severity Icon Key:**

| Icon     | Level | Meaning       |
| -------- | ----- | ------------- |
| 🟥Crit   | `0`   | Critical      |
| 🟥Alert  | `1`   | Alert         |
| 🟫Error  | `2`   | Error         |
| 🟧Warn   | `3`   | Warning       |
| 🟨Notice | `4`   | Notice        |
| 🟦Info   | `5`   | Informational |
| 🔘Debug  | `6`   | Debug         |
| ⚪️Trace  | `7`   | Trace         |

---

### 🧩 YAML Snippets

#### Configuration (`/config/configuration.yaml`)

```yaml
template: !include_dir_merge_list templates
```

#### Template Sensor (`/config/templates/syslog_receiver.yaml`)

```yaml
- trigger:
    - platform: event
      event_type: syslog_receiver_message

  sensor:
    - name: "Syslog Recent Alerts"
      unique_id: syslog_recent_alerts
      state: >
        {% set sev = trigger.event.data.severity | int(7) %}
        {% if sev <= 4 %}
          {% set msg = trigger.event.data.message %}
          {% set timestamp = msg[:15] %}
          {% set source = (msg | regex_findall('Source IP: (.*?),', ignorecase=True))[0] | default(trigger.event.data.source_ip) %}
          {% set type_match = msg | regex_findall('qlogd\\[\\d+\\]: (.*?) log:', ignorecase=True) %}
          {% set log_type = type_match[0] if type_match else 'unknown' %}

          {% if log_type == 'event' %}
            {% set user = (msg | regex_findall('Users: (.*?),', ignorecase=True))[0] | default('??') %}
            {% set content = (msg | regex_findall('Content: (.*?)\\u0000', ignorecase=True))[0] | default('...') %}
            [s{{ sev }}] {{ timestamp }} {{ user }} @{{ source }}: {{ content }}

          {% elif log_type == 'conn' %}
            {% set user = (msg | regex_findall('Users: (.*?),', ignorecase=True))[0] | default('??') %}
            {% set conn = (msg | regex_findall('Connection type: (.*?),', ignorecase=True))[0] | default('?') %}
            {% set action = (msg | regex_findall('Action: (.*?)\\u0000', ignorecase=True))[0] | default('?') %}
            [s{{ sev }}] {{ timestamp }} {{ user }} @{{ source }}: {{ conn }} -> {{ action }}

          {% else %}
            [s{{ sev }}] {{ timestamp }} Unknown log type @{{ source }}
          {% endif %}
        {% else %}
          {{ this.state }}
        {% endif %}

      attributes:
        log: >
          {% set sev = trigger.event.data.severity | int(7) %}
          {% set history = state_attr('sensor.syslog_recent_alerts', 'log') or [] %}
          {% if sev <= 4 %}
            {% set msg = trigger.event.data.message %}
            {% set timestamp = msg[:15] %}
            {% set source = (msg | regex_findall('Source IP: (.*?),', ignorecase=True))[0] | default(trigger.event.data.source_ip) %}
            {% set type_match = msg | regex_findall('qlogd\\[\\d+\\]: (.*?) log:', ignorecase=True) %}
            {% set log_type = type_match[0] if type_match else 'unknown' %}

            {% if log_type == 'event' %}
              {% set user = (msg | regex_findall('Users: (.*?),', ignorecase=True))[0] | default('??') %}
              {% set content = (msg | regex_findall('Content: (.*?)\\u0000', ignorecase=True))[0] | default('...') %}
              {% set line = "[s" ~ sev ~ "] " ~ timestamp ~ " " ~ user ~ " @" ~ source ~ ": " ~ content %}
            {% elif log_type == 'conn' %}
              {% set user = (msg | regex_findall('Users: (.*?),', ignorecase=True))[0] | default('??') %}
              {% set conn = (msg | regex_findall('Connection type: (.*?),', ignorecase=True))[0] | default('?') %}
              {% set action = (msg | regex_findall('Action: (.*?)\\u0000', ignorecase=True))[0] | default('?') %}
              {% set line = "[s" ~ sev ~ "] " ~ timestamp ~ " " ~ user ~ " @" ~ source ~ ": " ~ conn ~ " -> " ~ action %}
            {% else %}
              {% set line = "[s" ~ sev ~ "] " ~ timestamp ~ " Unknown log type @" ~ source %}
            {% endif %}

            {{ ([line] + history)[:5] }}
          {% else %}
            {{ history }}
          {% endif %}
```

NOTE: the severity level could change in two places `{% if sev <= 4 %}`. Currently it is under NOTICE severity level.

#### Dashboard Markdown Card

Use this in a **Markdown Card** on your dashboard:

```yaml
type: markdown
title: 🚨 NAS Syslog Alerts
content: |
  {% set log = state_attr('sensor.syslog_recent_alerts', 'log') or [] %}

  {% set sev_icons = {
    '0': '🟥Crit',
    '1': '🟥Alert',
    '2': '🟫Error',
    '3': '🟧Warn',
    '4': '🟨Notice',
    '5': '🟦Info',
    '6': '🔘Debug',
    '7': '⚪️Trace'
  } %}

  {% if log %}
  {% for line in log %}
    {% set sev = line[2:3] %}
    {% set icon = sev_icons[sev] if sev in sev_icons else '⚪️?' %}
  - {{ icon }} {{ line }}
  {% endfor %}
  {% else %}
  _No recent alerts_
  {% endif %}
```

---

### 💡 Tips

* The sensor only stores recent alerts. To expand the list, increase the slice (`[:5]`) in the sensor’s template.
* You can filter based on severity level or specific message keywords if needed.
* Useful for alerting on things like:

  * Disk failures
  * Login failures
  * Reboot confirmations
  * Network service status

---