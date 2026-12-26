# Pip updates

Update bundles for Pip, a prototype desktop app. Installed copies of Pip read `latest.json` here about once a
day and download the bundle it names.

- `latest.json`: the newest build, its checksum, and a signature.
- `bundle-<build>.json.gz`: Pip's own code for that build.

Pip only accepts a bundle whose signature matches the public key built into the app. The private key is not in
this repository. Nothing here is meant to be used by hand.
