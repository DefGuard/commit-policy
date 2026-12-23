# Commit Policy

This repository contains the allowlist of GPG keys that organization members may use to sign commits. All listed keys are generated on YubiKey hardware security keys.

## How it works

A GitHub Actions workflow in each protected repository reads `allowed-fingerprints.txt` and checks the commits in every pull request.

| Pull request from | Requirement |
|---|---|
| Organization member | Every commit must be signed with a key from the allowlist |
| External contributor | Commit signatures are not required |

A commit that claims to come from a maintainer must always be signed with an allowlisted key, even in an external pull request.

GitHub must also show the signature as **Verified**. Commits made in the GitHub web editor are signed by GitHub, not by a YubiKey, so they do not meet the requirement for members.

## Allowlist format

- One fingerprint per line
- 40 uppercase hexadecimal characters, no spaces
- The fingerprint of the key that signs the commits, which may be a subkey
- Lines starting with `#` are comments

This repository is public. Do not add names, usernames, email addresses, serial numbers, or attestation files, including in commit messages and pull requests.

## Adding a key

1. Generate the key directly on the YubiKey. Keys created on a computer and moved to the device are not accepted.
2. Require a touch for every signature:

   ```bash
   ykman openpgp keys set-touch sig on
   ```

3. Add the public key to your GitHub account under **Settings → SSH and GPG keys**.
4. Get the fingerprint from a commit signed with the key:

   ```bash
   git log -1 --format=%GF
   ```

5. Create the attestation files and send them to the security team through a private channel:

   ```bash
   ykman openpgp keys attest sig attest.pem
   ykman openpgp certificates export att att.pem
   ```

6. Open a pull request that adds the fingerprint to `allowed-fingerprints.txt`.

Register your backup YubiKey as well. It has its own key and its own fingerprint.

## Reviewing a request

Before approving, the security team confirms that:

- the attestation certificate chain leads to a Yubico root certificate
- the attested fingerprint matches the one in the pull request
- the serial number belongs to a YubiKey issued to the requester

## Lost or compromised keys

Report a lost, stolen, or compromised YubiKey to the security team immediately through a private channel. Do not open a public issue.

The security team removes the fingerprint from the allowlist. The key owner revokes the key and removes it from their GitHub account.

Removing a fingerprint does not affect commits that are already merged. Open pull requests with commits signed by that key must be re-signed.

## External contributors

You do not need a YubiKey or an entry in this list to contribute. Open a pull request in the relevant repository as usual.