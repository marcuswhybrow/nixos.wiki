Solutions to pain-points in nix:

## Flake Dev Shell Won't Parse

I use [direnv](https://direnv.net/) with [nix-direnv](https://github.com/nix-community/nix-direnv) to drop into project flake devshells automatically. Occasionally a devshell's nix store derivation fails to parse (I don't know why). To fit it run

```shell
nix-store --verify --check-contents --repair
```

There's a flake sub-command that's way faster that limits the repair scope to flake outputs, but I forgot what it was.