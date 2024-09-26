Solutions to pain-points in nix:

## Flake Dev Shell Won't Parse

I use [direnv](https://direnv.net/) with [nix-direnv](https://github.com/nix-community/nix-direnv) to drop into project flake devshells automatically. Occasionally a devshell's nix store derivation fails to parse (I don't know why). To fix, try deleting the derivation using 

```shell
sudo nix store delete /nix/store/hash-package.drv --ignore-liveness
direnv reload
```

There's a flake sub-command that worked for me too, but I forgot what it was.

## Flake.nix Unexpected End of File

Sometimes I'll come back to a nix flake project and when direnv tries to load the devshell the entire flake (in the nix store) is empty somehow? The error looks like this:

```
❯ cd ray-peat-rodeo-nimrod/
direnv: loading ~/Repos/ray-peat-rodeo-nimrod/.envrc
direnv: using flake
warning: Git tree '/home/marcus/Repos/ray-peat-rodeo-nimrod' is dirty
error: syntax error, unexpected end of file

       at /nix/store/hwygpxzivxhzsldn0k09i4gdimv1c4xf-source/flake.nix:1:1:

            1|
             | ^
```

Just deleting the nix store package seems to allow it to sought itself out.

```shell
sudo nix store delete /nix/store/hwygpxzivxhzsldn0k09i4gdimv1c4xf-source --ignore-liveness
direnv reload
```
