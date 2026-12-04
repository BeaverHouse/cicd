# Agent Instructions

This repository is public by design. Anyone can read every file, commit message and pull request in it.

Never commit a secret: a password, token, API key, private key, kubeconfig or anything else that grants access the public must not have. A secret lives in the secret manager and reaches a cluster through an `ExternalSecret`, as [Secret Management](README.md#secret-management) describes.
