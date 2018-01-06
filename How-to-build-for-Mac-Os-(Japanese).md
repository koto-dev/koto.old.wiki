# koto mac-devのビルド方法
## 対応OS
OS X 10.12 Sierra ~
### バイナリ版を使用する場合
こちらからダウンロードしてください。  
https://github.com/koto-dev/koto/releases/download/171228/171228_koto1.0.13_mac_64bit.zip

### 自分でビルドする場合

ビルドに必要なものをダウンロードします。

Homebrew from http://brew.sh  
Xcode Command Line Tools: https://itunes.apple.com/us/app/xcode/id497799835?mt=12

```
brew install autoconf autogen automake binutils protobuf coreutils wget curl
```
すべてのインストールが終わりましたら、ターミナルに以下のコマンドを入力します。
```
cd
git clone https://github.com/koto-dev/koto.git
cd koto
git checkout mac-dev
./zcutil/build.sh --disable-rust -j
```

さらにproving keysもダウンロードします。  
少し時間がかかりますのでお待ち下さい。  
proving keyは`~/Library/Application\ Support/ZcashParams`に入っています。

```
./src/fetch-params.sh
```
## ファイルの配置場所
`~/Library/Application\ Support/koto`フォルダを作り、 `koto.conf` を `~/Library/Application\ Support/koto/koto.conf`のように配置します。  

```
mkdir -p ~/Library/Application\ Support/koto
echo "rpcuser=username" >>~/Library/Application\ Support/zcash/zcash.conf
echo "rpcpassword=password" >>~/Library/Application\ Support/Zcash/zcash.conf
```
## Kotoの使い方
こちらを御覧ください。  
koto.confの配置場所は違いますが使い方は同じです。  
[Kotoの使い方](https://github.com/koto-dev/koto/wiki/%E8%A7%A3%E8%AA%AC#%E3%83%9E%E3%82%A4%E3%83%8B%E3%83%B3%E3%82%B0)