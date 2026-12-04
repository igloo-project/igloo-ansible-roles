# Requirements

powo.utils (https://github.com/powo-roles/powo.utils) is required.

*postgresql* embedded role is replaced by https://github.com/igloo-project/roles-postgresql
*postgresql_cluster* embedded role is replaced by https://github.com/igloo-project/roles-postgresql-cluster

# History

## 2026-12-04

`item.invocation` is removed in loop as it triggers an error

## 2026-12-04

If `playbook_httpd_conf_robots_txt` is not empty, Apache HTTPD configuration includes `X-Robots-Tag: noindex, nofollow` header.

You can opt-out header setup with `playbook_httpd_conf_robots_headers_disabled: true`.

Headers are not applied if `playbook_httpd_conf_robots_txt` is empty.

## 2026-11-18

```yaml
# default value changed from
playbook_kobackup_dump_target_path: "/data/services/backup/psql"
# to
playbook_kobackup_dump_target_path: "/data/services/backup/pgsql"

# default value is not a constant
playbook_kobackup_dump_sudo: false

# default value now includes a .dmp suffix
playbook_kobackup_dump_target_basename: "{{ playbook_postgresql_database }}.dmp"

# fix default description for kobackup timer from
playbook_kobackup_timer_description: "Runs igloo metabase kobackup"
# to
playbook_kobackup_timer_description: "Runs igloo kobackup"

```

Override `playbook_kobackup_dump_target_path` if needed.

Override `playbook_kobackup_dump_sudo` if needed.

If you use default setup for target basename, your backup now uses a .dmp suffix.
If your target folder already contains backups, you need to clean old backup manually
as kobackup cleaning no longer matches your extension-less old backups.

kobackup service adds HOME environment setting to prevent restic failure.

```
Environment=HOME=%h
```

Do not create and set permissions for all kobackup `backup_paths`. Only ensure that `dumps_infos[*].target_path` exists.

`playbook_kobackup_dump_hostname`, `playbook_kobackup_dump_username`, `playbook_kobackup_dump_password` maps to `playbook_postgresql_host`, `playbook_postgresql_user` and `playbook_postgresql_password`. No special behavior if host is *localhost*. Use empty variables and `playbook_kobackup_dump_username: postgres` to use a local socket if needed.


## Older

* 2018-11-16: package state=installed deprecated, use present (ansible related)
* 2018-07-28: tomcat8 renamed tomcat (work for tomcat 9.x)
* 2018-07-28: postgresql moved to https://github.com/igloo-project/roles-postgresql
* 2018-07-28: postgresql\_cluster moved to https://github.com/igloo-project/roles-postgresql-cluster
* 2018-07-28: delivery and firewall added
* 2018-07-28: dropped letsencrypt, use git@github.com:igloo-project/ansible-letsencrypt.git
