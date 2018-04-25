# VGM Player (RasPi to RE Modele Interface 向け, C言語バージョン)

## ビルド方法

1. WiringPi をインストールする。（必要であれば）
   ```
   $ sudo apt-get install wiringpi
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

## 実行方法

### ヘルプメッセージ
   ```
   $ ./vgmplayer --help
   ```

### 実行例
   ```
   $ ./vgmplayer --module=YM2151 /path-to-dir/mysong.vgz
   ```
