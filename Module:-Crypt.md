
-- Extrait du Wiki de SXP -- 

## Role

The **crypt** module provides all the cryptographic primitives used across the project.
* Key management
* Encryption
* Signatures
* Hashing

The following asymmetric encryption schemes are implemented:
* El Gamal for encryption and signature
* Serpent for encryption

The **crypt** is used by the **controller** in `controller.manager.CryptManagerDecorator` to enforce all cryptographic aspects.
