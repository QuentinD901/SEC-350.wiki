# Rich Rules on Rocky
  * ```firewall-cmd --permanent --zone=public --add-rich-rule='rule family=”ipv4” source address=”<management_server_ip>” service name=”ssh” accept'```
  * ```firewall-cmd --zone=public --permanent --remove-service=ssh```