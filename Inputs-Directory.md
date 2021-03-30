IBeam will look for a directory specified in the `IBEAM_INPUTS_DIR` environment variable (`/srv/inputs` by default). This directory is used by IBeam to provide files required by the Gateway. Note that these files will override any existing files if there is a conflict. 

Currently the following files are recognised and supported:

* conf.yaml - for [Gateway configuration][gateway-configuration]
* cacert.jks - for [TLS certificate support][proprietary-tls-certificate]
* cacert.pem - for [TLS certificate support][proprietary-tls-certificate]

When using IBeam as a Docker image, you can pass the files to your container by [mounting a volume][docker-volumes] on runtime:

```posh
docker run -v /host/path/to/inputs:/container/path/to/inputs [OTHER_OPTIONS] voyz/ibeam
```

Remember that `/container/path/to/inputs` must be pointed to by `IBEAM_INPUTS_DIR` environment variable in the container.

----
Default `conf.yaml` used by IBeam is a slightly modified version of the file that is originally distributed with the Gateway. The additions facilitate using the Gateway in a Docker container. If you provide IBeam with a custom `conf.yaml` it is recommended you use the following file as the starting point:
```
ip2loc: "US"
proxyRemoteSsl: true
proxyRemoteHost: "https://api.ibkr.com"
listenPort: 5000
listenSsl: true
svcEnvironment: "v1"
sslCert: "vertx.jks"
sslPwd: "mywebapi"
authDelay: 3000
portalBaseURL: ""
serverOptions:
  blockedThreadCheckInterval: 1000000
  eventLoopPoolSize: 20
  workerPoolSize: 20
  maxWorkerExecuteTime: 100
  internalBlockingPoolSize: 20
cors:
  origin.allowed: "*"
  allowCredentials: false
webApps:
  - name: "demo"
    index: "index.html"
ips:
  allow:
    - 192.*
    - 131.216.*
    - 127.0.0.1
    - 0.0.0.0
    - 172.17.0.*
  deny:
    - 212.90.324.10
```

----
#### Next
Learn about [Gateway Configuration][gateway-configuration]

[gateway-configuration]: https://github.com/Voyz/ibeam/wiki/Gateway-Configuration
[proprietary-tls-certificate]: https://github.com/Voyz/ibeam/wiki/TLS-Certificates-and-HTTPS#proprietary-tls-certificates
[docker-volumes]: https://docs.docker.com/storage/volumes/