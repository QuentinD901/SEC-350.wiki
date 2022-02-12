# Configure Syslog Server
  * Allow Ports through Firewall
  * ```
    sudo firewall-cmd --add-port=514/udp --add-port=514/tcp --permanent
    sudo firewall-cmd --reload
    ```

  * Edit .conf to recieve messages
  * ```bash
    sudo vi /etc/rsyslog.conf
    ```
  * Uncomment the following:
  * ```bash
    $ModLoad imudp
    $UDPServerRun 514
    ```
  * ```bash
    $ModLoad imtcp
    $TCPServerRun 514
    ```

# Configure Syslog Client
  * Create config file
  * ```bash
    sudo nano /etc/rsyslog.d/sec350.conf
    ```
  * Add the following to the file:
  * ```bash
    user.notice @SyslogServerIP
    ``` 
  * Restart Syslog Service
  * ```bash
    sudo systemctl restart rsyslog
    ```

# Custom Drop-In File
  * [03-sec350.conf](https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf)
    * This configuration file will dynamically create and name files based upon hostname, date and process name. Input over udp 514 is associated with the RemoteDevice ruleset which in turn uses the dynamic template configuration called “DynFile”.

# Log Authorization Events
  * Edit Client Config, append:
  * ```
    authpriv.* @LogIP
    ```

# RIP
  * First remove all static route info if there is any
  * On fw01 - input:
  * ```
    set protocols rip [LAN-interface]
    set protocols rip network [DMZ-CIDR]
    ```
  * On fw-mgmt - input:
  * ```
    set protocols rip [LAN-interface]
    set protocols rip network [MGMT-CIDR]
    ```
    # Tweak NAT on fw01
      * create new rule 
      * ```
        set nat source rule 20 source address 172.16.200.0/28
        set nat source rule 20 translation address masquerade 
        ```