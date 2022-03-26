# Wireguard Install
  * [Install Here](https://www.wireguard.com/install/)

# Edge01 
* Wireguard
  * ```
    set interfaces wireguard wg0 address '10.0.99.1/24'
    set interfaces wireguard wg0 peer traveler-quentin allowed-ips '10.0.99.100/32'
    set interfaces wireguard wg0 peer traveler-quentin public-key traveler-key-goes-here
    set interfaces wireguard wg0 port '51820'
    run generate pki wireguard key-pair install interface wg0

* VPN Firewall Config
  * ```
    set firewall name VPN-to-LAN default-action 'drop'
    set firewall name VPN-to-LAN enable-default-log
    set firewall name VPN-to-LAN rule 10 action 'accept'
    set firewall name VPN-to-LAN rule 10 description '10.0.99.100 Initiate Connect to MGMT01:3389/tcp'
    set firewall name VPN-to-LAN rule 10 destination address '172.16.200.11'
    set firewall name VPN-to-LAN rule 10 destination port '3389'
    set firewall name VPN-to-LAN rule 10 protocol 'tcp'
    set firewall name VPN-to-LAN rule 10 source address '10.0.99.100'
    set zone-policy zone VPN interface wg0
    set zone-policy zone VPN from LAN firewall name LAN-to-VPN
    set zone-policy zone LAN from VPN firewall name VPN-to-LAN
    ```

# FW-MGMT
* VPN Firewall Config
  * ```
    set firewall name VPN-to-MGMT default-action 'drop'
    set firewall name VPN-to-MGMT enable-default-log
    set firewall name LAN-to-MGMT rule 17 action 'accept'
    set firewall name LAN-to-MGMT rule 17 description '10.0.99.100 Initiate Connect to MGMT01:3389/tcp'
    set firewall name LAN-to-MGMT rule 17 destination address '172.16.200.11'
    set firewall name LAN-to-MGMT rule 17 destination port '3389'
    set firewall name LAN-to-MGMT rule 17 protocol 'tcp'
    set firewall name LAN-to-MGMT rule 17 source address '10.0.99.100'
    ```

# Traveler
  * Add Edge01 private key generated on traveler
  * Add Edge01 public key from Edge01
  * Add WAN IP of Edge01

# MGMT
  * Enable RDP