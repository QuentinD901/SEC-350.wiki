# Indexes
  * Within Graylog go to: System > Indices
    * Create index set
      * Assign Name, Description, and Index Prefix
        * Index Prefix is an elasticsearch index that allows for us to segregate the management of messages. 
        * For example, for Zeek logs is "zeek"

# Streams
  * Within Graylog go to: Streams
    * Create stream
      * Assign Title, Description, and Index set
        * Index set should associate with an Index you created
        * For Zeek, use the ZeekIDS
      * Remove matches from 'All messages' stream
# Stream Rules Rules
  * Within Graylog go to: Streams > ZeekIDS (or other Stream) > Manage Rules
    * Add stream rule (Zeek example)
      * Field: tag
      * Field: match regular expression
      * Field: zeek_*

# Extractors (Invalid User example)
  * Within Graylog go to: Systems> Inputs > Manage Syslog UDP extractors (or other input)
    * Get started 
    * Load log that you want to use to create extractor
    * Select full message > grok pattern extractor type
    * In the pattern input
      * ``` invalid user\s*%{USERNAME:sshd_invalid_user}? from %{IP:sshd_client_ip}```