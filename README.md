# git-vault

git-vault is a 100% bash posix secure vault for a minimal gitbash windows environment.

It is based on 3 tools:

  - git-pass: a gitbash port of the POSIX password-store (aka UNX pass command).
  - git-cert: a gitbash port of the EsayRSA tools for manipulating cerificates.
  - git-jwt:  a gitbash parser/generator (and signer/verifier) of JWT tokens.

Git-Vault offers the following services:

  - GPG passphrase-protected secure vault (using password-store directories).
  - private passwords
  - encrypted files
  - shared secrets
  - private certificates
  - tls cert signing
  - tls cert verification
  - jwt token signing
  - jwt token verification
  - Powershell vault

