# Koto MacOSのビルド方法

ビルドに必要なものをダウンロードします。

Homebrew from http://brew.sh  
Xcode Command Line Tools: https://itunes.apple.com/us/app/xcode/id497799835?mt=12

```
brew install autoconf autogen automake binutils protobuf coreutils wget curl
```

OS X YosemiteかOS X El Capitanの場合はllvmもインストールします。
```
brew install llvm
```

すべてのインストールが終わりましたら、ターミナルに以下のコマンドを入力します。
ただし，OS X YosemiteかOS X El Capitanはzcutil/mac-build.diffをzcutil/mac-10.11.diffに読み替えて下さい。
```
cd
git clone https://github.com/KotoDevelopers/koto.git
cd koto
git checkout develop
patch -p1 < zcutil/mac-build.diff
./zcutil/build.sh
```

さらにproving keysもダウンロードします。  
少し時間がかかりますのでお待ち下さい。  
proving keyは`~/Library/Application\ Support/ZcashParams`に入っています。

```
./zcutil/fetch-params.sh
```
## ファイルの配置場所
`~/Library/Application\ Support/koto`フォルダを作り、 `koto.conf` を `~/Library/Application\ Support/koto/koto.conf`のように配置します。  

```
mkdir -p ~/Library/Application\ Support/koto
echo "rpcuser=username" >>~/Library/Application\ Support/koto/koto.conf
echo "rpcpassword=password" >>~/Library/Application\ Support/koto/koto.conf
```
## Kotoの使い方
こちらを御覧ください。  
koto.confの配置場所は違いますが使い方は同じです。  
[Kotoの使い方](https://github.com/KotoDevelopers/koto/wiki/%E8%A7%A3%E8%AA%AC#%E3%83%9E%E3%82%A4%E3%83%8B%E3%83%B3%E3%82%B0)