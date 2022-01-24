# Configure Hostname
  * Set Hostname
  * ```
    set system host-name HOST_NAME-HERE
    ```

# Configure Interfaces
  * Set Description
  * ```
    set interfaces ethernet ethX description DESCRIPTION-HERE
    ```

  * Set IP on Interface
  * ```
    set interfaces ethernet ethX address IPADDRESS/MASK
    ```

  * NAT Config
  * ```
    set nat source rule 10 description "DESCRIPTION"
    set nat source rule 10 outbound-interface ethX
    set nat source rule 10 source address IP-ADDRESS/CIDR
    set nat source rule 10 translation address masquerade
    ```

# Configure Gateway & DNS
  * Set Route
  * ```
    set protocols static route 0.0.0.0/0 next-hop ROUTER_IP
    ```

  * Set DNS
  * ```
    set system name-server DNS_IP
    ```

# Change Password
  * Set or Update User Password
  * ```
    set system login user [username] authentication plaintext-password [password]
    ```