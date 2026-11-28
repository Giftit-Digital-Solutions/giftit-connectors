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

The current files are **test builds**. No till has run them yet. Giftit tests
them with the IT team of each merchant: send an email to
[engineering@giftitapp.co](mailto:engineering@giftitapp.co) before you
install them, and use a sandbox key first.

## Check a download

- Each release has a `SHA256SUMS.txt`. In PowerShell:
  `Get-FileHash .\<file> -Algorithm SHA256`
- Every `.exe` and `.dll` is code-signed by **One Human Labs LLC**, the
  company that makes Giftit. In PowerShell:
  `Get-AuthenticodeSignature .\<file>` must show `Valid`.

## License

The Giftit files are licensed under the [Apache License 2.0](LICENSE). The
Dynamics 365 Commerce installers also contain Microsoft's Commerce installer
framework, which stays under Microsoft's license terms.
