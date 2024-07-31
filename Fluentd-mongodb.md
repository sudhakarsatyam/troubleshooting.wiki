Install fluentd
----------------

https://docs.fluentd.org/installation/install-by-deb



Install mongo db plugin 
------------------------------------------
fluent-gem install fluent-plugin-mongodb


------------------------------------------
config file  --fluent.conf

update config file with below


<source>
  @type tail
  path /path/*.json  ## # update the path and extension as needed
  pos_file /path/vapt.json.pos
  tag mongodb.json
  format json
</source>

<match mongodb.json>
  @type mongodb
  database security_audit_db
  collection security_audit_trails
  hosts localhost:27017 
  flush_interval 10s
</match>
