# 7. Scenarios

## Cloud approach (no ARM board)

   * User receives from us (if we're hosting the platform) or from their own sysadmin (if they choose to host the bundle on their own) the following:
       * url to software bundle instance
       * user \& password

   * User logs in with their user/password to this URL and is able to use the system.

## Federated Approach (ARM boards)

## User Scenarios A

These scenarios describe deployments in which there is a single Liquid Node (ARM board). This board can be configured to support journalist collaboration via either WiFi or LAN. Multiple journalists can connect and collaborate on the network.

---
[[images/User Scenario A - WiFi.png]]

In the default scenario, the board is configured as a WiFi hotspot, DHCP server, and DNS server. The following configuration options must be set in the `config.yml` file on the board's USB key:

```yaml
liquid_hostname: liquidnode.liquid
admin_user:
  name: admin

network:
  lan:
    wifi:
      ssid: foo
      password: bar
    mode: dhcp_server
```

After the board has booted and the user connects to the hotspot, collaboration services will be available to the user at the specified hostname.

See the [sample configuration files](https://github.com/liquidinvestigations/liquidinvestigations/tree/master/sample_configs) for reference.

---
[[images/User Scenario A - LAN.png]]

In this scenario, the board is configured as a DHCP and DNS server. The following configuration options must be set in the `config.yml` file on the board's USB key:

```yaml
liquid_hostname: liquidnode.liquid
admin_user:
  name: admin

network:
  lan:
    interface: eth0
    mode: dhcp_server
```
After the board has booted, collaboration services will be available to the user at the specified hostname.

See the [sample configuration files](https://github.com/liquidinvestigations/liquidinvestigations/tree/master/sample_configs) for reference.


## User Scenarios B

These scenarios describe deployments in which there are multiple Liquid Nodes (ARM boards). These boards can be configured to support journalist collaboration via either WiFi or LAN (we currently do not support mixing WiFi and LAN). Multiple journalists can connect and collaborate on the network.

---
[[images/User Scenario B - Multi Node - WiFi.png]]

In this scenario, one board is configured as a DHCP and DNS server. The other is configured as a DHCP client. The following configuration options must be set in the `config.yml` file on the boards' USB keys:

## 'Primary' Node:
```yaml
liquid_hostname: primary.liquid
admin_user:
  name: admin

network:
  lan:
    interface: wlan0
    wifi:
      ssid: foo
      password: bar
    mode: dhcp_server
```

## 'Secondary' Node:
```yaml
liquid_hostname: secondary.liquid
admin_user:
  name: admin

network:
  wan:
    interface: wlan0
    wifi:
      ssid: foo
      password: bar
    mode: dhcp_client
```

After the board has booted, collaboration services will be available to the user at the specified hostname.

See the [sample configuration files](https://github.com/liquidinvestigations/liquidinvestigations/tree/master/sample_configs) for reference.

---
[[images/User Scenario B - Multi Node - LAN.png]]

In this scenario, one board is configured as a DHCP and DNS server. The other is configured as a DHCP client. The following configuration options must be set in the `config.yml` file on the boards' USB keys:

## 'Primary' Node:
```yaml
liquid_hostname: primary.liquid
admin_user:
  name: admin

network:
  lan:
    interface: eth0
    mode: dhcp_server
```

## 'Secondary' Node:
```yaml
liquid_hostname: secondary.liquid
admin_user:
  name: admin

network:
  wan:
    interface: eth0
    mode: dhcp_client
```

After the board has booted, collaboration services will be available to the user at the specified hostname.

See the [sample configuration files](https://github.com/liquidinvestigations/liquidinvestigations/tree/master/sample_configs) for reference.