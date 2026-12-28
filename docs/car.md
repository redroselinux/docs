# Car

### Car was rewritten in D as 4.0 and this version will be released soon; the docs will of course be completely rewritten after this.

<details>
  <summary>4.0 docs</summary>


  # `car`

Car is the package manager for Redrose Linux. It has been rewritten multiple times and is written in D (historically Nim, C and Python :sob:). It has its own package format `.car.tar.zst` (historically `.tar.zst` and `install_script` :sob:). It can install other package types, too: `.pkg.tar.zst` (Arch Linux), `.deb` (Debian) and AppImage. It is made to be quick. For storing settings and records it uses SQLite3 instead of the old approach (making a new file for everything). The newly released 4.0 version can also be used as a Dlang library.

## Argument stacking

Car's argument parser lets you stack commands. This can increase speed when you have a lot of operations to run, because the init process of Car's database usually takes about 1-2 milliseconds. 

This is an example of argument stacking: 

```bash
car repo listup delete hello repo package info example install example
```

## `--help`

Show a help message.

This help message is also used to generate these docs!

## `repo pick`

Pick from Car repositories for initialization.

Car comes without any repositories set up for you. In this state, you canonly install local packages. This command shows some repos you can select for remote packages.

## `repo add`

```bash
car repo add <url>
```

Add a repository by URL.

## `repo delete`

```bash
car repo delete <url>
```

Remove a repository by URL.

## `repo listup`

Update the package list.

Many people confuse `update` and `listup`. In Redrose words, updating is what Debian calls upgrading. `listup` is the equivalent of `update` in `apt` wording. 

While `update` does call `listup`, `repo add` and `delete` don't, and you will have to run this manually. If you regularly run `update`, you don't have to run `listup` regularly and vice versa (that is not very ideal, though).

## `repo list`

List all installed repos.

## `repo generate`

```bash
car repo generate <dir> <out> <url prefix>
```

Generate a repository from a directory of packages.

In Car 3.x this used to be the job of `car-repo-init`, however nowadays it is done using just Car itself.

## `info`

```bash
car info <package>
```

Show detailed information of a remote package.

repo package

## `search`

```bash
car search <package>
```

Search for a remote package.

repo package

## `install`

```bash
car install <package> <package2> ...
```

Install a remote package

<small>(see also `repo listup` and `repo pick`/`add`)</small>

Unlike Car 3.0, you HAVE to use `--local` for local packages!!

## `install --local`

```bash
car install --local <package> <package2> ...
```

Install a local package (.car.tar.zst or .pkg.tar.zst)

## `install --debian`

```bash
car install --debian <package> <package2> ...
```

Install a local Debian package (.deb) - not guaranteed to work

## `install --appimage`

Install an AppImage - not guaranteed to work

## `delete`

Delete an installed package by name

## `update`

Update the whole system

As mentioned in `listup`, `update` does not only update the package list, but the whole system (of course including the package list). `listup` is for only the pkglist.


  
</details>

Car is a package manager made for Redrose Linux. It is created to be very minimalistic and is written in Nim.

## Most used commands
### `install`

Install packages. Supports Car `.tar.zst`, Pacman `.pkg.tar.zst`, AppImage, and DPKG `.deb` packages.

```bash
car install example
```

When downloading, Car does hash checks if `/etc/car/sha256-enable` exists. You can disable them for one run by using `--skip-sha256`.

Files are tracked in `/etc/car/saves/<pkg>`.
Remote Car packages are downloaded in parralel.

Aliases: `i`, `get`

### `delete`
Delete packages based on the `/etc/car/saves` files.

```bash
car delete example
```

### `list`
(3.16+) List all installed packages with their versions.

```bash
car list
```

### `tires`
(3.16+) List files belonging to an installed package.

```bash
car tires example
```

### `addrepo`
(3.16+) Add a repository/mirror to the mirror list. Mirrors are colon-separated in `/etc/car/mirror`.

```bash
car addrepo https://example.com/repo
```

### `listup`
Update the packagelist. Do not confuse with `update`.
Equivalent of `apt update` / `pacman -Sy`.

```bash
car listup
```

Note about repos:
- We will move our repo from Github to a normal server as the repo grows
- We will provide a tool to mirror the repo to your server so you can contribute a mirror.

When `car init` is run, repos are selected by the user.
However, `car init` is now mostly for reiniting, as the Redrose installer uses/will use the hidden `installer-init` command.
Set multiple mirrors/repos separated by `:` in `/etc/car/mirror`:
```
https://example.com/carrepo_packagelist:https://myrepo.org/car/packagelist
```
Use the `addrepo` command for adding repos.

Car handles the `://` in `https://` and skips it so the URL does not break.

### `update`
Update the packagelist, then upgrade all packages. In newer versions of Car, an update can delete or add packages based on what the maintainer says.
Equivalent of `apt update && apt upgrade` / `pacman -Syu`.

```bash
car update
```

In newer versions of Car, an update creates the `/etc/car/update` file, following our curated rolling-release cycle, updated on Friday. To force re-updating, delete this file (if the file is not identical to the new updated version, Car refuses to update).

(+3.18) Car can now update itself! Every update, it checks if a new Car version has been released.

#### Adding updates (for maintainers)

To create an update (done every Friday), you add a line starting with `UPDATE:`.
A blank update will just contain `:::` after that. What is between the first two `:` is the description. It must be original since it is written to the `/etc/car/update` file.
The second field is for packages to be added (divided by `,`) and the third one is for packages to be deleted.
The fourth one is an additional description. Example:

```
UPDATE:Standard Friday update, 29.05.2026:::No breaking changes.
```

Outputs:

```
→ Updating package list
→ ...
→ Standard Friday update, 29.05.2026
→ No breaking changes.
...
```


### `why`
Why is a package installed?

```bash
car why example
```

### `search`
Search for a package.

```bash
car search h
```

### `brake` / `release`
Pin a package to its current version (do not update it) / unpin it.

```bash
car brake example
car release example
```

### `init`
The `car init` command creates all important files that Car needs to function. It is run during installation of the system. To force init even when it was already done, use it with the `--force` flag.

When `car init` is run, repos are selected by the user.
However, `car init` is now mostly for reiniting, as the Redrose installer uses/will use the hidden `installer-init` command.

### `clearcache`
Clear all cache.

```bash
car clearcache
```

## Package format
Car uses a format similar to `.pkg.tar.zst` from `pacman`. A package has to be a zstd-compressed tarball, with a file named `car` inside of it. This is the metadata file.

Fields:
* `version`
  The version of the package.
  ```
version 0.1
  ```
* `dep`
  A dependency of the package. Each dependency gets collected and in the end it does matter that all the packages get installed. (linkin park ref)
  ```
dep libffi
  ```
* `exec`
  Execute a command after installation.
  ```
exec /bin/postinst
exec rm /bin/postinst
  ```
  If a command fails to execute, the user will get warned that the installation failed partially.

All the other files get copied into the root folder. This is an example file tree, from the `dbus` package:
```
├── car                  <- the metadata file
├── etc
│   ├── ...
│   └── sv               <- make sure your packages services go to sv, not service
│       └── dbus            (unless your package is a core package, do not symlink to /etc/service to enable it)
│           ├── log
│           │   └── run
│           └── run
└── ...
```

Installing a package saves all the files inside of the tarball into a file in `/etc/car/saves`.

## Packagelist format

```
packagename - downloadurl - sha256
version v0.1
```

The parses splits by ` - `; you cannot remove the spaces!

## Building from source

Car is a Nimble project, so you will need Nim and Nimble installed (they require a C compiler). Clone the repo:

```bash
git clone https://github.com/redroselinux/car
cd car
```

Then run the build command:

```bash
nimble build
```

# car-repo-init

## Building from source

Quick install; no package for now
```bash
git clone https://github.com/redroselinux/car-repo-init --depth 1
cd car-repo-init
dub build
sudo cp ./car-repo-init /usr/bin
cd ..
rm -rf car-repo-init
```

## Quick overview
`car-repo-init` is a tool for generating package repository listings from Car packages.

It scans a directory for `.tar.zst` files, extracts each one, reads the `car` metadata, and makes `packagelist` and `packagelist_long` files.

## Usage

```bash
car-repo-init gen -p https://example.com/repo/
```

Flags:
- `-p` (required) - URL prefix for the packages
- `-o` (optional, default: `packagelist`) - output file name
  The long packagelist name is derived from this; if `-o` is `smth`, the long packagelist goes to `smth_long`
- `-d` (optional, default: `.`) - directory to scan for `.tar.zst` files

## Output

- `packagelist` - package name, version
- `packagelist_long` - also includes dependency information

## Generating a website

The `gen-site.sh` script converts `packagelist_long` into an HTML page
with repository info (currently unused in Redrose sites):

```bash
./gen-site.sh packagelist_long index.html
```
