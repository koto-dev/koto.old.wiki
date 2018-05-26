# Koto for Windowsのビルド方法

Ubuntu ~~もしくは Windows Subsystem for Linux(WSL)~~ で以下の作業を行います。
- sudo update-alternatives実行時の選択肢ではposixを選択してください。

```
sudo apt-get install build-essential pkg-config libc6-dev m4 g++-multilib autoconf libtool ncurses-dev unzip git python python-zmq zlib1g-dev wget bsdmainutils automake curl
sudo apt-get install mingw-w64
git clone https://github.com/koto-dev/koto.git
cd koto
git checkout develop
patch -p1 < zcutil/win-build.diff
sudo update-alternatives --config x86_64-w64-mingw32-gcc
sudo update-alternatives --config x86_64-w64-mingw32-g++
./zcutil/build-win.sh
strip src/kotod.exe src/koto-cli.exe
```
srcディレクトリにkotod.exe, koto-cli.exeが存在すればビルドは成功です。
