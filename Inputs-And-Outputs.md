## <a name="inputs-directory"></a> Inputs Directory

IBeam will look for a directory specified in the `IBEAM_INPUTS_DIR` environment variable (`/srv/inputs` by default). This directory is used by IBeam to provide files required by the Gateway. Note that these files will override any existing files if there is a conflict. 

Currently the following files are recognised and supported:

* conf.yaml - for [Gateway configuration][gateway-configuration]
* cacert.jks - for [TLS certificate support][proprietary-tls-certificate]
* cacert.pem - for [TLS certificate support][proprietary-tls-certificate]
* custom 2FA handlers

When using IBeam as a Docker image, you can pass the files to your container by [mounting a volume][docker-volumes] on runtime:

```posh
docker run -v /host/path/to/inputs:/container/path/to/inputs [OTHER_OPTIONS] voyz/ibeam
```

Remember that `/container/path/to/inputs` must be pointed to by `IBEAM_INPUTS_DIR` environment variable in the container.

## <a name="outputs-directory"></a>Outputs Directory

IBeam will use the directory specified as `IBEAM_OUTPUTS_DIR` to output information about its process. 

----
#### Next
Learn about [IBeam Configuration][ibeam-configuration] and [Gateway Configuration][gateway-configuration]

[ibeam-configuration]: https://github.com/Voyz/ibeam/wiki/Gateway-Configuration
[gateway-configuration]: https://github.com/Voyz/ibeam/wiki/Gateway-Configuration
[proprietary-tls-certificate]: https://github.com/Voyz/ibeam/wiki/TLS-Certificates-and-HTTPS#proprietary-tls-certificates
[docker-volumes]: https://docs.docker.com/storage/volumes/