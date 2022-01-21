# Configure Interfaces
  * Set Description
  * ```bash
    set interfaces ethernet ethX description DESCRIPTION-HERE
    ```

  * Set IP on Interface
  * ```bash
    set interfaces ethernet ethX address IPADDRESS/MASK
    ```

  * NAT Config
  * ```bash
    set nat source rule 10 description "DESCRIPTION"
    set nat source rule 10 outbound-interface ethX
    set nat source rule 10 source address IP-ADDRESS/CIDR
    set nat source rule 10 translation address masquerade
    ```