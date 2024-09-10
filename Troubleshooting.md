Solutions to pain-points in nix:

## Flake Dev Shell Won't Parse

I use [direnv](https://direnv.net/) with [nix-direnv](https://github.com/nix-community/nix-direnv) to drop into project flake devshells automatically. Occasionally a devshell's nix store derivation fails to parse (I don't know why). To fix, try deleting the derivation using 

```shell
sudo nix store delete /nix/store/hash-package.drv --ignore-liveness
direnv reload
```

There's a flake sub-command that worked for me too, but I forgot what it was.