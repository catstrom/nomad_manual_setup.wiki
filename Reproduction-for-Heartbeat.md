## Reproduction for Heartbeat

Built a 3 server, 2 client cluster using the vagrant file in Nomad project.

1. Loaded Nomad 0.8.3 and configured cluster.

1. Nomad init.

1. Adjust count to 2 in vim.

1. Run job.

    ```
    nomad job run example.nomad
    ```
    ```
    ==> Monitoring evaluation "7d5245af"
    Evaluation triggered by job "example"
    Evaluation within deployment: "87296f3d"
    Allocation "705c42c7" created: node "ee8cab03", group "cache"
    Allocation "761828d6" created: node "4f2ff455", group "cache"
    Evaluation status changed: "pending" -> "complete"
    ==> Evaluation "7d5245af" finished with status "complete"
    ```
1. Observed example job running.


  

1. Looked for non-leader servers with heartbeat.

    ```
    curl -s $NOMAD_ADDR/v1/metrics | jq '.Gauges[] | select (.Name == "nomad.nomad.heartbeat.active")'
    ```

1. Powered off a server with heartbeats.

    We used the power off feature in Virtualbox to prevent the OS from properly closing connections.

1. Observed a client heartbeat timeout failure by seeing work reloaded onto different client node.

    ```
    root@nomad-server02:~# nomad status example
    ```
    ```
    ID            = example
    Name          = example
    Submit Date   = 2018-10-19T23:08:11Z
    Type          = service
    Priority      = 50
    Datacenters   = dc1
    Status        = running
    Periodic      = false
    Parameterized = false

    Summary
    Task Group  Queued  Starting  Running  Failed  Complete  Lost
    cache       0       0         2        0       1         0

    Latest Deployment
    ID          = 87296f3d
    Status      = failed
    Description = Failed due to unhealthy allocations

    Deployed
    Task Group  Desired  Placed  Healthy  Unhealthy
    cache       2        2       0        2

    Allocations
    ID        Node ID   Task Group  Version  Desired  Status    Created     Modified
    7fded566  4f2ff455  cache       0        run      running   51s ago     50s ago
    705c42c7  ee8cab03  cache       0        stop     complete  24m17s ago  28s ago
    761828d6  4f2ff455  cache       0        run      running   24m17s ago  21m17s ago
   ```
   
1. Verified log message indicating that client heartbeat failed was emitted in leader log.
 
 
   ```
   Oct 19 23:31:36 nomad-server01 nomad[4013]:     2018/10/19 23:31:36.757607 [WARN] nomad.heartbeat: node 'ee8cab03-a8de-a20d-1fb2-88cb72127211' TTL expired
   ```