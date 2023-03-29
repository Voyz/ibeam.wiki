
## Access Denied.

`Access Denied.` is a cryptic message that Gateway sends when it receives a request from an IP address it doesn't allow requests from. To fix it specify your client's IP address in the `conf.yaml` under `ips/allow` and ensure your IP is not listed in `ips/deny`.

Eg.:

```yaml
ips:
  allow:
    10.148.0.0
    10.149.*
```

Learn how to provide IBeam with a custom `conf.yaml` in [Gateway Configuration section][gateway-configuration].

This error can also appear when communicating with a locally running IBeam image using 'localhost' as the hostname of your request. To fix this, ensure `172.17.0.*` is listed in the `ips/allow`. See [#15][#15] for more.

## Hostname X doesn't match Y

This should only appear if you use your own TLS certificates. It means your certificate was created without specifying the client host IP or DNS you're trying to communicate from. You will need to recreate your certificates including the IP or DNS of the machine you're communicating from.

See the optional SAN specification in Step 1 of either [Keytool][using-keytool] or [OpenSSL][using-openssl] certificate generation.

## Invalid username password combination

There are some indications that the IP location from which you are attempting to log in may define whether this error could appear. Some users have observed that using a VPN can help with this issue.

See https://github.com/Voyz/ibeam/issues/100 for more.

[gateway-configuration]: https://github.com/Voyz/ibeam/wiki/Gateway-Configuration
[using-keytool]: https://github.com/Voyz/ibeam/wiki/TLS-Certificates-and-HTTPS#using-keytool
[using-openssl]: https://github.com/Voyz/ibeam/wiki/TLS-Certificates-and-HTTPS#using-openssl
[opt-env-vars]: https://github.com/Voyz/ibeam/wiki/Runtime-environment#optional-environment-variables
[#15]: https://github.com/Voyz/ibeam/issues/15