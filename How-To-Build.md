# Building
Install [bam](https://github.com/matricks/bam) 0.5.0 build tool. Compile it from source or get [precompiled binaries]
```
git clone https://github.com/RemakePower/teeworlds-lastday
cd teeworlds-lastday
```
Copy bam executable into teeworlds-lastday directory.

## Before Build
Should install dependencies.
Can refer to [ddnet](https://github.com/ddnet/ddnet) and [teeworlds](https://github.com/teeworlds/teeworlds)

## on Ubuntu / Mint / Debian
```bash
sudo apt install libicu-dev bam
bam server_debug
```

## on macOS
via [Homebrew](https://brew.sh):
```bash
brew install icu4c libmaxminddb
./bam server_debug_x86_64
```

## on Windows
Maybe not support