# Updating VyOS
  * Go to [vyos.net](https://vyos.net/get/nightly-builds/) and pick the iso you need
  * Within VyOS input the following (not in config):
  * ```
    add system image <URL TO ISO GOES HERE>
    ```
  * Follow the default for any prompts
  * reboot system
  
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

# NAT Config
  * ```
    set nat source rule 10 description "DESCRIPTION"
    set nat source rule 10 outbound-interface ethX
    set nat source rule 10 source address IP-ADDRESS/CIDR
    set nat source rule 10 translation address masquerade
    ```
  ## Port Forwarding   
    * Create Rule
    * ``` 
      set nat destination rule 10 description [DESCRIPTION]
      set nat destination rule 10 destination [port]
      set nat destination rule 10 inbound-interface [int]
      set nat destination rule 10 protocol [protocol]
      set nat destination rule 10 translation address [IP]
      set nat destination rule 10 translation port [port]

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

# SSH
  * Turn on SSH
  * ```
    set service ssh listen-address [IP]
    ```
  * Create public key (on rw01)
  * ```
    ssh-keygen -b 2048 -t rsa
    ```
  * Send Over to VYOS and Add Contents to Authorized Keys
  * ```
    scp /path/to/publickey user@remoteHost:/path/to/.ssh
    cat id_rsa.pub >> authorized_keys
    ```

# Log Authorization Events
  * Edit FW to Send Auth Messages
  * ```
    set system syslog host [LogIP] facility authpriv level info
    ```