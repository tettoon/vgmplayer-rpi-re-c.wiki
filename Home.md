# VGM / S98 プレーヤー (RasPi to RE Module Interface 向け, C言語バージョン)

## 概要
* RasPi to RE Module Interface 向けの VGM / S98 プレーヤーです。
* RasPi OPN Board, RasPi OPNA Board にも使用できます。

## ビルド方法

1. 必要なパッケージをインストールする。
   ```
   $ sudo apt-get install git wiringpi
   ```

   もしかしたら、次のような方法で WiringPi をインストールする必要があるかも知れない。

   RaspberryPi OS 64bit の場合
   ```
   $ wget https://github.com/WiringPi/WiringPi/releases/download/2.61-1/wiringpi-2.61-1-arm64.deb
   $ sudo dpkg -i wiringpi-2.61-1-arm64.deb
   ```
   RaspberryPi OS 32bit の場合
   ```
   $ wget https://github.com/WiringPi/WiringPi/releases/download/2.61-1/wiringpi-2.61-1-armhf.deb
   $ sudo dpkg -i wiringpi-2.61-1-armhf.deb
   ```

1. このリポジトリをクローンする。
   ```
   $ git clone https://github.com/tettoon/vgmplayer-rpi-re-c.git
   ```

1. ビルドする。
   ```
   $ cd vgmplayer-rpi-re-c
   $ make
   ```

## アップデート方法

1. 最新のファイルを取得する。
   ```
   $ git pull
   ```

1. 再ビルドする。
   ```
   $ make clean; make
   ```

## VGMプレーヤーの実行方法

* ヘルプメッセージを表示
  ```
  $ ./vgmplayer --help
  ```

* 実行例: YM2151 モジュールを演奏する
  ```
  $ ./vgmplayer --module=YM2151 /path-to-dir/mysong.vgz
  ```

* 実行例: プレイリストを指定して YM2151 モジュールを演奏する
  ```
  $ ./vgmplayer --module=YM2151 -l /path-to-dir/mysongs.m3u
  ```

## S98プレーヤーの実行方法

* ヘルプメッセージを表示
  ```
  $ ./s98player --help
  ```

* 実行例: YM2608 モジュールを演奏する
  ```
  $ ./s98player --module=YM2608 /path-to-dir/mysong.s98
  ```

* 実行例: プレイリストを指定して YM2608 モジュールを演奏する
  ```
  $ ./s98player --module=YM2608 -l /path-to-dir/mysongs.m3u
  ```

* 複数のモジュールに対応したデバイス (RasPi to RE Expansion Board 等) のために --module オプションにカンマ区切りで複数のモジュール名を与えることができる。