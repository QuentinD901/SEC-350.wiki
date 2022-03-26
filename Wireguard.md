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
    set zone-policy zone VPN interface wg0
    set zone-policy zone VPN from LAN firewall name LAN-to-VPN
    set zone-policy zone LAN from VPN firewall name VPN-to-LAN
    ```

# FW-MGMT
* VPN Firewall Config
  * ```
    set zone-policy zone VPN interface wg0
    set zone-policy zone VPN from LAN firewall name LAN-to-VPN
    set zone-policy zone LAN from VPN firewall name VPN-to-LAN
    ```

# Traveler
  * Add Edge01 private key generated on traveler
  * Add Edge01 public key from Edge01
  * Add WAN IP of Edge01

# MGMT
  * Enable RDP