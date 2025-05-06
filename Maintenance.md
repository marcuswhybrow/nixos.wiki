## Reducing Disk Usage

```shell
sudo nix store gc --verbose
```

Will remove (garbage collect) all unused Nix packages in `/nix/store`.

## Trash old Generations

```shell
sudo nix profile wipe-history --profile /nix/var/nix/profiles/system --older-than 14d
nix profile wipe-history # delete's current user's profile history
nix profile wipe-history --profile /home/username/.local/state/nix/profiles/profile # delete's an arbitrary user's profile history
```

Packages are considered active if they are part of a package linked in `/var/nix/profiles`. Each link constitutes a "generation" of the system which may be ran, and all packages required by a generation are considered active, and not deleted by Nix Store garbage collection.

List extant generations using `ls -tl /var/nix/profiles`.

Unlink any superfluous generation using, say, `sudo unlink /var/nix/profiles/system-3-link`.

Run `sudo nix store gc --verbose` again to remove any newly inactive packages from `/nix/store`.

## Trash Inactive Direnvs

```shell
rm -rf ~/Repos/.direnv
```

If using [nix-direnv](https://github.com/nix-community/nix-direnv) each project env becomes a gcroot that never goes inactive. Delete the `.direnv` directory to remove it as a gcroot.

## Trash `nix build` results

```
cd ~/Repos/SOME_PROJECT
unlink result

# Or find all the symlinks called "result" and unlink them
find ~/Repos -type l -name "result" -exec unlink {} \;
```

Any time you ran `nix build ~/Repos/SOME_PROJECT` it created a `result` symlinking into the nix store, which is a gcroot. Unlink it to allow GC.

## Visualise the Remainder

```
nix profile install nixpkgs#nix-du
nix profile install nixpkgs#graphviz
nix profile install nixpkgs#feh
nix-du -s=500MB | dot -Tsvg > store.svg
feh store.svg
```

## Disk Size Checking

```
nix run nixpkgs/nixos-unstable#dust -- / --limit-filesystem
```

Dust us useful visualiser of where the large files are on the filesystem.

### Shrinking WSL Disks

If your NixOS is hosted inside of WSL (Windows Subsystem for Linux) then it should be set to "sparse" mode to automatically shrink and grow the virtual disk using `wsl --manage NixOS -s true`. Sometime sparse mode doesn't shrink down to the correct size. To manually shrink it down, convert out of sparse mode, manually compact the virtual disk, then convert back to sparce mode:

```cmd
wsl --shutdown
wsl --manage NixOS -s false

diskpart
select vdisk file="C:\Users\marcu\NixOS\ext4.vhdx"
attach vdisk readonly
compact vdisk
detach vdisk
exit

wsl --manage NixOS -s true
```