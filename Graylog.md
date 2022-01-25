# Dependencies
  * Java
    * ```
      sudo yum install java-<version_number>-openjdk-headless.x86_64
      ```

  * MongoDB
    * Add Repo to /etc/yum.repos.d/
      * ```
        [mongodb-org-4.2]
        name=MongoDB Repository
        baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.2/x86_64/
        gpgcheck=1
        enabled=1
        gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc
        ```
    * Install
      * ```
        sudo yum install mongodb-org
        ```

  * Elasticsearch
    * Add Repo to /etc/yum.repos.d/
      * ```
        [elasticsearch-7.x]
        name=Elasticsearch repository for 7.x packages
        baseurl=https://artifacts.elastic.co/packages/oss-7.x/yum
        gpgcheck=1
        gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
        enabled=1
        autorefresh=1
        type=rpm-md
        ```
    * Install
      * ```
        sudo yum install elasticsearch-oss
        ```
    * Modify elasticsearch.yml
      * ```bash
        sudo tee -a /etc/elasticsearch/elasticsearch.yml > /dev/null <<EOT
        cluster.name: graylog
        action.auto_create_index: false
        EOT
        ```
  
# Graylog
  * Install 
    * ```
      sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.2-repository_latest.rpm
      sudo yum install graylog-server graylog-enterprise-plugins graylog-integrations-plugins graylog-enterprise-integrations-plugins
      ```
  * Modify config file
    * Assign password to password_secret
    * Assign password's hash to root_password_sha2 
    * Assign IP to http_bind_address
  * Firewall ports
    * ```
      firewall-cmd --add-port=9000/tcp --permanent
      firewall-cmd --add-port=1514/udp --permanent
      firewall-cmd --reload
      ```
  * Modify client
    * Append port 1514 to client config