# RHEL Performance Automation

[![License: GPLv3+](https://img.shields.io/badge/license-GPLv3%2B-brightgreen.svg)](https://www.gnu.org/licenses/gpl-3.0)

Ansible playbooks for RHEL performance monitoring automation.

## Contents

* [inventory](inventory)
  * Example inventory
* [perf_monitor_install_minimal.yml](perf_monitor_install_minimal.yml)
  * Playbook to install minimal setup without central monitoring
* [perf_monitor_install_monitor.yml](perf_monitor_install_monitor.yml)
  * Playbook to install setup with central monitoring configured
* [perf_monitor_install_push.yml](perf_monitor_install_push.yml)
  * Playbook to install setup with hosts pushing metrics to a collector

Depending on the environment and requirements separate playbooks and/or
vars files, group vars, variables defined in an inventory, or some other
approach might be appropriate for providing monitoring configuration.
These examples aim to provide a known-good starting point for typical
installations.

## Quick Usage Example

These playbooks use the `metrics` Ansible role which is included in the
Red Hat supported _RHEL system roles_ Ansible collection. It is
available as an RPM or from Red Hat Automation Hub for AAP, please see
the links below. In essence, the playbooks configure
[Performance Co-Pilot (PCP)](https://pcp.io/) with given features.

For a complete RHEL performance guide and PCP usage examples, see
[this page](https://myllynen.github.io/rhel-performance-guide/).

To use these playbooks on Fedora, the required package is
`linux-system-roles`, then change the included role names from
`redhat.rhel_system_roles.metrics` to `linux-system-roles.metrics`.

In an environment without Ansible Automation Platform (AAP) install the
needed RPM packages from the standard repositories on a "control node".
It must be possible to connect from the control node to all the hosts
and become as the superuser there:

```
# Install Ansible and the role on your control node,
# this is needed only where the playbook will be run
sudo dnf install ansible-core rhel-system-roles
```

To install the minimal setup on any number of hosts without a central
monitoring host for the environment, use the provided minimal setup
playbook as follows:

```
# Edit inventory to match the local environment
# Add hosts where to do basic PCP setup in the monitor group
vi inventory
# Review the playbook before using it
less perf_monitor_install_minimal.yml
# Install minimal RHEL performance monitoring setup
ansible-playbook -i inventory perf_monitor_install_minimal.yml
```

If needed, specify the connecting user with `-u` and/or prompt for the
sudo password with `-K` and/or the SSH connection password with `-k`.

To install a setup where one host provides a central Grafana Web UI and
visualization of metrics from all hosts in the environment, use the
provided monitoring setup playbook as follows:

```
# Edit inventory to match the local environment
# Add the host where to setup Grafana in the grafana group
# Add hosts where to do basic PCP setup in the monitor group
vi inventory
# Review the playbook before using it
less perf_monitor_install_monitor.yml
# Install RHEL performance monitoring setup with Web UI
ansible-playbook -i inventory perf_monitor_install_monitor.yml
```

The Grafana Web UI will be available on the configured host at
http://localhost:3000. Port 3000 is not opened in the firewall, use SSH
tunneling to access it. The target in this example is the host in the
Ansible grafana group, i.e., the one with Grafana Web UI:

```
ssh -L 127.0.0.1:3000:localhost:3000 rhel1.example.com
```

Change the default admin/admin password on first login.

To install a setup where hosts push their metrics to one collector
host, which then needs no access to the hosts, use the provided push
setup playbook as follows (requires RHEL 9.10/10.4 or newer):

```
# Edit inventory to match the local environment
# Add the host receiving the metrics in the collector group
# Add hosts pushing their metrics in the monitor group
vi inventory
# Review the playbook before using it
less perf_monitor_install_push.yml
# Install RHEL performance monitoring setup with push
ansible-playbook -i inventory perf_monitor_install_push.yml
```

The pushed metrics are stored on the collector host per pushing host
under /var/log/pcp/pmproxy, for example:

```
pmrep -a /var/log/pcp/pmproxy/rhel2.example.com -p -B MB :vmstat
```

After the setup is complete, see
[RHEL PCP guide](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/monitoring_and_managing_system_status_and_performance/monitoring-performance-with-performance-co-pilot)
and also its section on
[accessing Grafana Web UI](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/monitoring_and_managing_system_status_and_performance/setting-up-graphical-representation-of-pcp-metrics#accessing-the-grafana-web-ui).

## See Also

See also
[https://github.com/linux-system-roles/metrics](https://github.com/linux-system-roles/metrics).

See also
[https://console.redhat.com/ansible/automation-hub/repo/published/redhat/rhel_system_roles](https://console.redhat.com/ansible/automation-hub/repo/published/redhat/rhel_system_roles).

See also
[https://github.com/myllynen/rhel-ansible-roles](https://github.com/myllynen/rhel-ansible-roles).

See also
[https://myllynen.github.io/rhel-performance-guide/](https://myllynen.github.io/rhel-performance-guide/).

See also
[https://www.redhat.com/en/blog/automate-performance-metrics-collection-and-visualization-rhel-system-roles](https://www.redhat.com/en/blog/automate-performance-metrics-collection-and-visualization-rhel-system-roles).

See also
[https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/monitoring_and_managing_system_status_and_performance/monitoring-performance-with-performance-co-pilot](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/monitoring_and_managing_system_status_and_performance/monitoring-performance-with-performance-co-pilot).

## License

GPLv3+
