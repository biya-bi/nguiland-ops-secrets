# Environment secrets

This repository holds environment-level secrets consumed during Flux bootstrap.
Platform application secrets are managed in the `platform-secrets` repository.

Create an environment SSH credential Secret with:

```sh
scripts/create-ssh-secret.sh <environment> <secret_name> <private_key_file> <key_type> <host>
```

For example:

```sh
SOPS_AGE_KEY_FILE="${HOME}/.nguiland/local/sops/age/keys" \
  scripts/create-ssh-secret.sh local ssh-credentials "${HOME}/.ssh/id_rsa" rsa github.com
```

The generated SSH Secret is reconciled in the environment namespace and is used
by Flux to fetch private Git sources. Platform application secrets are managed
in the `platform-secrets` repository.
