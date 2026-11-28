# Giftit connectors

The files a merchant installs to accept Giftit gift cards at a till. This
repository holds the built files only, as
[releases](https://github.com/Giftit-Digital-Solutions/giftit-connectors/releases).
The setup guides are in the Giftit developer docs: <https://app.giftitapp.co/docs>.

## Microsoft Dynamics

Guide: <https://app.giftitapp.co/docs/dynamics>

| File | Your product | Where you install it |
|---|---|---|
| `Giftit.Commerce.StoreCommerce.Installer.exe` | Dynamics 365 Commerce | Each register that has its own Hardware Station. |
| `Giftit.Commerce.HardwareStation.Installer.exe` | Dynamics 365 Commerce | A Hardware Station that many registers use. |
| `Giftit.Commerce.PaymentProcessor.dll` | Dynamics 365 Commerce | Commerce headquarters. It adds the payment connector `GIFTIT`. |
| `giftit-ax2012-pos.zip` | Dynamics AX 2012 Retail POS | Each till. The zip contains the plug-in, the setup tool and the setup guide. |

Start with a sandbox key. If you need help while you integrate, send an email
to [engineering@giftitapp.co](mailto:engineering@giftitapp.co) and tell us
your product and its version.

## Magento 2

Guide: <https://app.giftitapp.co/docs/magento>

| File | What |
|---|---|
| `giftit-module-giftcard-<version>.zip` | The module `giftit/module-giftcard` for Magento Open Source and Adobe Commerce. |
| `giftit-module-giftcard-hyva-checkout-<version>.zip` | The package for a Hyvä Checkout store. Install it after the module. |

Put the zip, not unzipped, in a folder on the Magento server. Then, from the
Magento root:

```sh
composer config repositories.giftit artifact /path/to/that/folder
composer require giftit/module-giftcard:^1.0
```

The guide has the full steps.

## Java POS systems

Guide: <https://app.giftitapp.co/docs/pos>

| File | What |
|---|---|
| `giftit-pos-client-<version>-all.jar` | The Giftit client library for a Java till (Java 11 or newer). One jar with no other dependency: add it to the classpath of your POS. |

## Check a download

- Each release has a `SHA256SUMS` file. In PowerShell:
  `Get-FileHash .\<file> -Algorithm SHA256`
- Giftit Digital Solutions makes these files. Every Windows `.exe` and `.dll` is
  code-signed with the certificate of **One Human Labs LLC**, so that you
  can verify a file and match its signer. In PowerShell:
  `Get-AuthenticodeSignature .\<file>` must show `Valid` and the signer
  `One Human Labs LLC`.

## License

The Giftit files are licensed under the [Apache License 2.0](LICENSE). The
Dynamics 365 Commerce installers also contain Microsoft's Commerce installer
framework, which stays under Microsoft's license terms.
