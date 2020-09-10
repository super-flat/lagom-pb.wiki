[lagom-pb](https://github.com/super-flat/lagom-pb) comes bundled with an interface that can help encrypt both events and state. Once the encryption is implemented all events and state are safely encrypted and decrypted both on the [Write Side](Write-Model) and [Read Side](Read-Model)

The encryption will help protect sensitive data. At the moment the encryption does not cover key management system and it will be enhanced in the future to offer more functionalities.

The encryption interface to implement is `io.superflat.lagompb.encryption.ProtoEncryption`