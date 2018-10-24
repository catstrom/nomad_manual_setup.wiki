
Welcome to the nomad_manual_setup wiki!


1. Install nomad binary
wget https://releases.hashicorp.com/nomad/0.8.3/nomad_0.8.3_linux_amd64.zip 

```
unzip it and copy the nomad binary to /usr/local/bin/
```

2. Create nomad service & enable nomad service
create /etc/systemd/system/nomad.service

cat nomad.service
[Unit]
Description=Nomad Agent
Requires=network-online.target
After=network-online.target

[Service]
Restart=on-failure
ExecStart=/usr/local/bin/nomad agent -config="/etc/nomad.d/nomad.hcl"
ExecReload=/bin/kill -HUP $MAINPID
KillSignal=SIGTERM
User=root
Group=root

[Install]
WantedBy=multi-user.target

```
systemctl enable nomad
```

3. Create data dir
```
mkdir -p /opt/nomad/data
```

4. Copy nomad config file & start nomad

Server nodes:

Copy /etc/nomad.d/nomad.hcl

cat nomad.hcl

```
log_level = "DEBUG"
data_dir = "/opt/nomad/data"
bind_addr = "10.199.0.13"
# Enable the server

server {
  enabled = true
  bootstrap_expect = 3
  retry_join = [ "10.199.0.11", "10.199.0.12" ]
}
```

Client nodes:

```
log_level = "DEBUG"
data_dir = "/opt/nomad/data"
bind_addr = "10.199.0.21"
client {
  enabled = true
  servers = [ "10.199.0.12", "10.199.0.13", "10.199.0.11" ]
}
```

```
systemctl start nomad
```

5. Some useful commands for verification

```
nomad status
nomad server members
nomad job run example.nomad
nomad job stop -purge example
watch nomad status example
curl -s $NOMAD_ADDR/v1/metrics | jq '.Gauges[] | select (.Name == "nomad.nomad.heartbeat.active")'
curl $NOMAD_ADDR/v1/allocations
curl $NOMAD_ADDR/v1/evaluations

```