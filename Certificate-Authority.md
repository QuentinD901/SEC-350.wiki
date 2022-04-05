# Rich Rules on Rocky
  * **Secure local FW**
  * ```firewall-cmd --permanent --zone=public --add-rich-rule='rule family=”ipv4” source address=”<management_server_ip>” service name=”ssh” accept'```
  * ```firewall-cmd --zone=public --permanent --remove-service=ssh```

# [Configure CA](https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-a-certificate-authority-ca-on-centos-8)

# [Create and Sign Certificate Request](https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-a-certificate-authority-ca-on-centos-8#optional-creating-and-signing-a-practice-certificate-request)

# [SSL/TLS for NGINX](https://nginx.org/en/docs/http/configuring_https_servers.html)

# [Adding Trusted Cert to Windows](https://windowsreport.com/install-windows-10-root-certificates/)

