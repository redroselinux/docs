# `car`

## Car was rewritten in D recently and some parts of Redrose may not function right now; see latest news-reader article

Car is the package manager for Redrose Linux. It has been rewritten multiple times and is written in D (historically Nim, C and Python :sob:). It has its own package format `.car.tar.zst` (historically `.tar.zst` and `install_script` :sob:). It can install other package types, too: `.pkg.tar.zst` (Arch Linux), `.deb` (Debian) and AppImage. It is made to be quick. For storing settings and records it uses SQLite3 instead of the old approach (making a new file for everything). The newly released 4.0 version can also be used as a Dlang library.

## Argument stacking

Car's argument parser lets you stack commands. This can increase speed when you have a lot of operations to run, because the init process of Car's database usually takes about 1-2 milliseconds. 

This is an example of argument stacking: 

```bash
car repo listup delete hello repo package info example install example
```

## `--never-interact`

Do not use interactive elements

## `--root`

Set a different root directory

## `--cache-dir`

Set a different cache dir (relative paths use the current directory)

## `--help`

Show a help message.

This help message is also used to generate these docs!

## `repo pick`

```bash
car repo pick (--local <file>)
```

Pick from Car repositories for initialization.

Car comes without any repositories set up for you. In this state, you canonly install local packages. This command shows some repos you can select for remote packages. 
You can also use a local file for this, used in the Redrose installer which runs completely offline.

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

## `brake`

```bash
car brake <package>
```

Stop a package from being changed in any way

## `release`

```bash
car release <package>
```

Release a package after using the `brake` command

