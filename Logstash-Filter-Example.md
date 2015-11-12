Logstash (in conjunction with Elastic Search and Kibana) can be used to visualize the log data.

![Kibana Example](https://i.imgur.com/Zr7Mx2W.png)

And example filter might look like

```
filter {
    if [type] == "cachestats" {
        grok {
            match => { "message" => "%{DATA:cachestatus_timestamp},%{NUMBER:cachestatus_pid},%{DATA:cachestatus_type},%{DATA:cachestatus_id},%{NUMBER:cachestatus_milliseconds}" }
            add_field => [ "received_at", "%{@timestamp}" ]
            add_field => [ "received_from", "%{host}" ]
        }
        mutate {
          convert => { "cachestatus_milliseconds" => "integer" }
        }
    }
}
```

[More information on setting up an ELK stack](https://www.digitalocean.com/community/tutorials/how-to-install-elasticsearch-logstash-and-kibana-elk-stack-on-ubuntu-14-04).