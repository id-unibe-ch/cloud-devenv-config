# terraform-config

## Usage

You have to add following structure to enable the shared configuration.

`devenv.yaml`

```yaml
# yaml-language-server: $schema=https://devenv.sh/devenv.schema.json
imports:
  - cloud-config

inputs:
  cloud-config:
    url: github:id-unibe-ch/cloud-devenv-config?dir=terraform-config&ref=v3
    flake: false
```

This example pins the shared configuration to a rolling tag (see [here](../README.md) for an explanation. If you want the latest version / another tag you can specify that with the `ref` url parameter.

The `devenv.nix` can be an empty configuration block:

`devenv.nix`

```nix
{
  pkgs,
  lib,
  config,
  inputs,
  ...
}:
{

}
```
