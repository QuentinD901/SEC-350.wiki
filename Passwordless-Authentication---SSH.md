# Creating a Password-less Authenticated User
  * generate SSH key pair
    * ``` ssh-keygen -t rsa -b 4096 ```
  * copy public key to remote server
    * ``` ssh-copy-id remote_username@server_ip_address ```
  * SSH into server without a password :)

# Invalid known_hosts 
  * delete it
    * ``` sudo rm  known_hosts ``` 