# How to build for Mac OS

Homebrew from http://brew.sh  
Xcode Command Line Tools: https://itunes.apple.com/us/app/xcode/id497799835?mt=12

list of brew packages you'll need installed
```
brew install autoconf autogen automake binutils protobuf coreutils wget curl
```

You also need install llvm in case of OS X Yosemite or OS X El Capitan
```
brew install llvm
```


Get all that installed, then download and compile koto with the following commands:
Replace zcutil/mac-build.diff with zcutil/mac-10.11.diff in case of OS X Yosemite or OS X ElCapitan
```
cd
git clone https://github.com/KotoDevelopers/koto.git
cd koto
git checkout develop
patch -p1 < zcutil/mac-build.diff
./zcutil/build.sh
```

Then download the proving keys:
```
./zcutil/fetch-params.sh
```
proving keys include `~/Library/Application\ Support/ZcashParams`
## Configuration
Create the `~/Library/Application\ Support/koto` directory and place a `koto.conf` at `~/Library/Application\ Support/koto/koto.conf` 

```
mkdir -p ~/Library/Application\ Support/koto
echo "rpcuser=username" >>~/Library/Application\ Support/koto/koto.conf
echo "rpcpassword=password" >>~/Library/Application\ Support/koto/koto.conf
```
## How to use koto
https://github.com/KotoDevelopers/koto/wiki/%E8%A7%A3%E8%AA%AC#%E3%83%9E%E3%82%A4%E3%83%8B%E3%83%B3%E3%82%B0