# Fiewall Configurations
  * [fw01](https://github.com/QuentinD901/SEC-350/blob/main/fw01-config)
  * [fw-mgmt](https://github.com/QuentinD901/SEC-350/blob/main/fw-mgmt-config)

# SSH Logs & Control
  * Specify specific listen port
    * ```
      set service ssh listen-address [listen-IP]
      ```
  * Enable Logging
    * ```
      set service ssh log level verbose
      ```
  * Allow for logs to be sent
    * ```
      set system syslog host [log01-IP] facility kern level debug
      ```
  * Format logs
    * ```
      set system syslog host [log01-IP] format octet-counted
      ```
  * Specify port to send
    * ```
      set system syslog host [log01-IP] port [Port] (1514)
      ```

# Sync Windows Server Time
  *  Retrieve latest config 
     * ```
       w32tm /config /syncfromflags:manual /manualpeerlist:pool.ntp.org
       ```
  *  Stop Service
     * ```
       net stop w32time
       ```
  *  Start Service
     * ```
       net start w32time
       ```
  *  Sync Time
      * ```
       w32tm /resync
       ```
  *  Check Sync
     * ```
       w32tm /query /source
       ```

# Active Directory & DNS
  * Install AD
    * ```
      Add-WindowsFeature AD-Domain-Services
      ```
  * Set DC, Domain Name, and Install DNS
    * ```
      Install-ADDSForest -DomainName [domain] -InstallDNS
      ```