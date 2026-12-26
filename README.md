# bingbang
BingBang is a collection of primarily Ethereum development shell scripts that I like to install on any system I am working on. 

## Usage

1. Clone BingBang.
2. Add the repo to your PATH.
3. ...
4. PROFIT!

## Scripts

### cargo-clappy

Takes advantage of Rust Cargo's [ability to be extended](https://doc.rust-lang.org/book/ch14-05-extending-cargo.html) with custom commands. Running `cargo clappy` in the directory of Rust project will trigger clippy to be run in a super strict mode.

### chivium

Installs ChromeDriver and Selunium on Ubuntu 20.04. Based
on [@dannymota's](https://gist.github.com/dannymota/0878e11b901a46f491f19190f0acb4be) version of [@ziadoz's gist](https://gist.github.com/ziadoz/3e8ab7e944d02fe872c3454d17af31a5). Use sudo when running.

### cloc-git

Breaks down all the lines of code in a github repository. From [this Stack Overflow post](https://stackoverflow.com/a/29012789).

### dogtag

Tags the current git repo with a version and pushes the tag to origin. The version must be
three numbers separated by dots. Anything else is refused before git is touched.

```
$> dogtag 1.2.3
```

Creates the annotated tag `v1.2.3` with the message `version 1.2.3`, then runs
`git push origin --tag`.

### doly

Runs a locally built copy of [lilypond](http://lilypond.org/index.html). Needs to have $LILY_SRC_DIR set
to the source directory.

### drink

Drink gets Eth from the [Ropsten Ethereum Testnet](https://ropsten.etherscan.io/). 

By default it will use [my Testnet wallet](https://ropsten.etherscan.io/address/0x16a94747d128c3ebb779ce32a9ecf125f3f89799) unless you declare the TESTNET_WALLET environment variable. Run the command more than once a day and you will be greylisted for 24 hours. 

### futuretense

Runs the download and install script from [apple/tensorflow_macos](https://github.com/apple/tensorflow_macos) which installs
a virtual python3.8 environment with tensorflow that will run on an M1 macbook. 

### gisha

Updates all git repos in subdirectories relative to where called. 

```
$> gisha --go
```

### git-crawl

Magnus Stahre's wonderful [git-crawl script](https://github.com/magnusstahre/git-stuff). I don't claim any legal rights to his code. I just like it.

### glovely

Launches Balatro on macOS with the [Lovely](https://github.com/ethangreen-dev/lovely-injector) mod
loader injected, by running the game directory's `run_lovely_macos.sh`. Looks in the standard Steam
location unless $BALATRO_DIR is set. Any arguments are passed through to the game.

### prune

Removes git branches that are no longer needed. A branch goes if it is merged into the main
branch, or if its upstream on origin is gone (for example, after a squash-merged PR). Works on
local branches and on origin. The main branch, master, develop and the current branch are
never touched.

```
$> prune        # dry run: lists what would go, changes nothing
$> prune --go   # runs git fetch --prune, then deletes
```

### mdtxt

Strips markdown down to its text. Headings, emphasis, link syntax, list markers
and table pipes lose their punctuation but keep their words. Front matter, fenced
code blocks, images, horizontal rules, HTML comments and reference definitions are
dropped entirely. Reads files or stdin, writes to stdout, no dependencies beyond
awk and sed.

```
$> mdtxt README.md
$> mdtxt README.md > README.txt
$> cat README.md | mdtxt
$> mdtxt *.md | wc -w
```

### rndpwd

Generates a random password. Taken from [this article](https://www.howtogeek.com/howto/30184/10-ways-to-generate-a-random-password-from-the-command-line/) by [@LowellHeddings](https://twitter.com/lowellheddings).

### testnet

Fires up a local geth Ropsten(aka testnet) instance.

### wasmcheck

Finds problems with the Rust wasm toolchain and prints the command that fixes each one, such as
an out of date `wasm-pack`, a missing `wasm32-unknown-unknown` target, or a `wasm-bindgen` CLI
that doesn't match the crate. It only suggests; it never installs anything.

```
$> wasmcheck                  # check the installed tools
$> wasmcheck make pkg         # run a build, then explain the problems it printed
$> wasmcheck - < build.log    # explain the problems in a saved log
```

When given a command, it exits with that command's status. Otherwise it exits 1 if there is
something to fix.
