# USCE APT repository

The publication workflow builds a signed APT repository from published GitHub
release packages. The package target is **Ubuntu 22.04 (Jammy), amd64**, matching
the native DEB build from UltraStar-CE/USCE#313.
Other Ubuntu series, Debian releases and architectures need their own package
build and installation checks before being added. An AppImage remains available
for other Linux installations.

The archive is hosted at [ultrastar-ce.github.io/apt](https://ultrastar-ce.github.io/apt/).

## Installation

On Ubuntu 22.04 amd64, paste the following block into a terminal. It downloads
the [APT source file](https://ultrastar-ce.github.io/apt/usce.sources), which
includes the public signing key scoped to this repository.

```sh
(
set -e
if ! command -v curl >/dev/null; then
  sudo apt update
  sudo apt install curl
fi
source_file=$(mktemp)
trap 'rm -f -- "$source_file"' EXIT
curl -fsSL https://ultrastar-ce.github.io/apt/usce.sources -o "$source_file"
sudo install -m 0644 "$source_file" /etc/apt/sources.list.d/usce.sources
sudo apt update
sudo apt install usce
)
```

Later versions arrive through normal APT updates. The package name is `usce`,
so it does not replace the distribution's `ultrastardx` package.

The public signing key fingerprint is `3ABECBE6C88AA77D8356596A7CBAC6F702CA6EE5`.

## One-time maintainer setup

1. Stable release downloads must include `USCE-linux-deb-VERSION.deb` and its
   entry in `SHA256SUMS`.
2. Enable **Settings / Pages / Build and deployment / GitHub Actions** for
   `UltraStar-CE/apt`. Check the `github-pages` deployment environment rules.
3. Create a dedicated archive signing key on a trusted local machine, keeping
   a backup of the key and its revocation certificate. For example:

   ```sh
   gpg --quick-generate-key 'USCE package archive' rsa3072 sign 2y
   gpg --list-secret-keys --with-fingerprint
   gpg --armor --export-secret-keys FULL_PRIMARY_FINGERPRINT > usce-signing-key.asc
   ```

   Add its armored secret export as the Actions secret `APT_SIGNING_KEY` and
   its passphrase as `APT_SIGNING_PASSPHRASE`. Never commit the secret export.
   An unprotected dedicated key can omit the passphrase secret.
4. Set the repository variable `APT_SIGNING_FINGERPRINT` to the full 40-digit
   primary-key fingerprint. This enables publication. Record that public
   fingerprint here before advertising the install command to users.
5. Run **Publish signed APT repository** once from `main`, or wait for its hourly check after publishing a stable USCE release. No workflow publishes a
   draft release on the maintainer's behalf.

## Publication and maintenance

`apt-repository.yml` checks published USCE releases hourly, or runs manually
from `main`. It checks out trusted `main`, enumerates all release pages, ignores
drafts/prereleases, and checks DEB bytes against each release's checksum file.
Releases without a DEB are omitted; they never appear as an available package.

The archive keeps up to three stable package versions, newest first, within an
800 MiB package budget to fit GitHub Pages. Packages use versioned
pool paths; APT metadata is rebuilt and published as one Pages deployment.
The signing job has no repository write permission and uses a temporary GnuPG
home. Only the separate deployment job receives Pages/OIDC write permissions.
Pull-request tests receive no signing secrets or deployment permissions.

Metadata expires after 180 days. A manual publication renews it without creating
a game release. Keep the archive key valid; changing its primary key requires
an explicit client trust/key migration, not just replacing the server key file.
If any preparation, verification or signing step fails, deployment does not run
and the previously published site remains in place.

`apt-repository-check.yml` tests a local signed repository with a real APT
client and a disposable test key. It downloads a package without installing or
running its contents, and verifies rejection of signature tampering. Run locally:

```sh
python3 -m unittest discover -s tools -p test_apt_repository.py -v
```
