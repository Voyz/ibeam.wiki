### Credentials
Whether running using an image or as standalone, IBeam expects IBKR credentials to be provided as environment variables. We recommend you start using IBeam with your [paper account credentials][paper-account], and only switch to production account once you're ready to trade.

* `IBEAM_ACCOUNT` - IBKR account name 
* `IBEAM_PASSWORD` - IBKR account password

IBeam expects an optional third credential `IBEAM_KEY`. If provided, it will be used to decrypt the password given in the `IBEAM_PASSWORD` variable. [cryptography.fernet][fernet] decryption is used, therefore to encrypt your password use:

```python
from cryptography.fernet import Fernet
key = Fernet.generate_key()
f = Fernet(key)
password = f.encrypt(b"your_ibkr_password123")
print(f'IBEAM_PASSWORD={password}, IBEAM_KEY={key}')
```

If any of the required credentials environment variables is not found, user will be prompted to enter them directly in the terminal.

For example your credentials may be set as:

```
IBEAM_ACCOUNT=my_account_name
IBEAM_PASSWORD=gAAAAABh96EWoJqeRDznN_Lwhojs6CYK5PNH-_U6zMLH1Mz0GS_0Ybn55szSAMfV-86Z-I_GcUR-4BnkR1Ku-xctvTx_0Axu04OUEg65P9h8FbdBOl7cwSNVgbw21htjaleIzUnol92I
IBEAM_KEY=O8yhCTp0WekfQ90Hn4hepnQjrPfiuhXRBMkGuJeumDQ=
```

### <a name="standalone-environment"></a>Standalone environment 

When running standalone, IBeam requires the following to be present:

* [IBKR Client Portal API Gateway][gateway]
* [Java JRE capable of running the Gateway][jre]
* [Google Chrome][chrome]
* [Chrome Driver][chrome-driver]

Additionally, the following environment variables:

* `IBEAM_CHROME_DRIVER_PATH` - path to the Chome Driver executable
* `IBEAM_GATEWAY_DIR` - path to the root of the Gateway 

Note that you can chose to not use the `ibeam_starter.py` script and instantiate and use the `ibeam.gateway_client.GatewayClient` directly in your script instead. This way you will be able to provide any of the credentials, as well as the Chrome Driver and Gateway paths directly upon construction of the `GatewayClient`.

----
#### Next
Learn about [Inputs And Outputs][inputs-and-outputs] and [IBeam Configuration][ibeam-configuration]


[fernet]: https://cryptography.io/en/3.2.1/fernet/
[gateway]: https://interactivebrokers.github.io/cpwebapi/
[jre]: https://www.java.com/en/download/
[chrome]: https://www.google.com/chrome/
[chrome-driver]: https://chromedriver.chromium.org/downloads
[paper-account]: https://guides.interactivebrokers.com/am/am/manageaccount/aboutpapertradingaccounts.htm
[ibeam-configuration]: https://github.com/Voyz/ibeam/wiki/IBeam-Configuration
[gateway-configuration]: https://github.com/Voyz/ibeam/wiki/Gateway-Configuration
[inputs-and-outputs]: https://github.com/Voyz/ibeam/wiki/Inputs-And-Outputs





