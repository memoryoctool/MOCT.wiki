To ensure that the moct.exe you downloaded was built from the official GitHub repository and hasn’t been tampered with, you can use Sigstore's cosign verify-blob command.

`cosign verify-blob moct.exe --bundle moct.exe.sigstore.json --certificate-identity=https://github.com/memoryoctool/MOCT/.github/workflows/build.yml@refs/heads/main --certificate-oidc-issuer=https://token.actions.githubusercontent.com`

You can get moct.exe.sigstore.json from releases page. Also you will need to install [cosign](https://docs.sigstore.dev/cosign/system_config/installation/).

This allows you to verify:

* The file’s integrity (hasn’t been changed)
* Its provenance (was built in the correct GitHub workflow from source)
