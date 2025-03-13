## Installation

Docker image (recommended):
```posh
docker pull voyz/ibeam
```

Standalone:
```posh
pip install ibeam
```

## Startup

### Using Docker image (recommended)

IBeam's Docker image is configured to work out of the box. Run the IBeam image exposing the port 5000 and providing the environment variable credentials either [directly or through a file][docker-envs].

Using env.list file:
```posh
docker run --env-file env.list -p 5000:5000 voyz/ibeam
```

Providing environment variables directly:
```posh
docker run --env IBEAM_ACCOUNT=your_account123 --env IBEAM_PASSWORD=your_password123 -p 5000:5000 voyz/ibeam
```

Verify the Gateway is running inside of the container by calling:
```posh
curl -X GET "https://localhost:5000/v1/api/iserver/auth/status" -k
```

### Standalone 

The entrypoint of IBeam is the `ibeam_starter.py` script. When called without any arguments, the script will start the Gateway (if not currently running) and will attempt to authenticate (if not currently authenticated).

```posh
python ibeam_starter.py
```

Note that you will need additional environment requirements to run IBeam standalone. Read more about it in [Standalone Environment][standalone-environment]

Following exclusive flags can be provided when running the starter script:

* `-a`, `--authenticate` - Authenticate the currently running gateway.
* `-k`, `--kill` - Kill the gateway.
* `-m`, `--maintain` - Maintain the gateway.
* `-s`, `--start` - Start the gateway if not already running.
* `-t`, `--tickle` - Tickle the gateway.
* `-u`, `--user` - Get the user info.
* `-c`, `--check` - Check if session is authenticated.

Additionally the following flag can be supplied with any other flags to log additional runtime information:

* `-v`, `--verbose` - More verbose output.

Verify the Gateway is running as standalone by calling:
```posh
curl -X GET "https://localhost:5000/v1/api/iserver/auth/status" -k
```

### Once started

Once the Gateway is running and authenticated you can communicate with it like you would normally. Please refer to [Interactive Brokers' documentation][gateway] for more.

IBeam comes with an example [verify_connection.py][verify-connection-file] file which performs basic communication with the Gateway using commonly available libraries.

----
#### Next
Learn about [Runtime Environment][runtime-environment]

[docker-envs]: https://docs.docker.com/engine/reference/commandline/run/#set-environment-variables--e---env---env-file
[runtime-environment]: https://github.com/Voyz/ibeam/wiki/Runtime-environment
[standalone-environment]: https://github.com/Voyz/ibeam/wiki/Runtime-environment#standalone-environment
[gateway]: https://interactivebrokers.github.io/cpwebapi/
[verify-connection-file]: https://github.com/Voyz/ibeam/blob/master/support/verify_connection.py