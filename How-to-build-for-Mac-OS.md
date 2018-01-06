# How to build for Mac OS


## Get started
### Requirements 
OS X v10.12 Sierra or later
###  Download Binary

https://github.com/koto-dev/koto/releases/download/171228/171228_koto1.0.13_mac_64bit.zip

### Compile it yourself

Homebrew from http://brew.sh  
Xcode Command Line Tools: https://itunes.apple.com/us/app/xcode/id497799835?mt=12

list of brew packages you'll need installed
```
brew install autoconf autogen automake binutils protobuf coreutils wget curl
```
Get all that installed, then download and compile koto with the following commands:
```
cd
git clone https://github.com/koto-dev/koto.git
cd koto
git checkout mac-dev
./zcutil/build.sh --disable-rust -j
```

Then download the proving keys:
```
./src/fetch-params.sh
```
proving keys include `~/Library/Application\ Support/ZcashParams`
## Configuration
Create the `~/Library/Application\ Support/koto` directory and place a `koto.conf` at `~/Library/Application\ Support/koto/koto.conf` 

```
mkdir -p ~/Library/Application\ Support/koto
echo "rpcuser=username" >>~/Library/Application\ Support/zcash/zcash.conf
echo "rpcpassword=password" >>~/Library/Application\ Support/Zcash/zcash.conf
```
## How to use koto
https://github.com/koto-dev/koto/wiki/%E8%A7%A3%E8%AA%AC#%E3%83%9E%E3%82%A4%E3%83%8B%E3%83%B3%E3%82%B0