# ev3devのセットアップ～ファイル共有環境構築
ホストPC:Win7 64bit

公式の開発環境ガイド
[http://etrobocon.github.io/etroboEV3/](http://etrobocon.github.io/etroboEV3/)

[https://github.com/ETrobocon/etroboEV3/wiki](https://github.com/ETrobocon/etroboEV3/wiki)

## ev3devセットアップ
[http://www.ev3dev.org/docs/getting-started/](Getting Started with ev3dev)の手順に従います

1. [Download for LEGO MindStorms EV3]からイメージをダウンロード
1. [https://etcher.io/](https://etcher.io/)のサイトに行きイメージ焼きツールをダウンロード
1. PCにSDカードを刺し、イメージ焼きツールを起動、手順に従ってダウンロードしたイメージを書き込む
1. イメージを焼いたSDをEV3本体にさして起動(起動後、[http://www.ev3dev.org/docs/getting-started/](Getting Started with ev3dev)のStep4の様な画面が出れば成功)

## ev3devとUSBでネットワーク共有～ssh接続
[http://www.ev3dev.org/docs/tutorials/connecting-to-the-internet-via-usb/](Connecting to the Internet via USB)の手順に従います。
1. ホストPCの「デバイスとプリンタ」画面を開く
1. EV3本体とPCをminiUSBで接続
1. 自動でドライバがインストールされる(Windows10)※Windows7は下記参照
1. コントロールパネルより、ネットワーク設定画面にて、インターネット接続済みのアダプタを右クリック→プロパティ→共有
1. ネットワークを介して～をチェックして共有を許可する
1. 共有アドレスが表示されるのでメモする
1. USB接続時に追加されたネットワークアダプタを右クリック→プロパティ→IPv4の設定を開く
1. メモした共有IPを入力
1. teratermなど、ターミナルソフトをホストPCにインストール
1. ターミナルソフトでEV3(192.168.137.3)に接続
> ID:robot
> pass:maker

* 構築時の環境ではwindowsの共有IP:192.168.137.1
* EV3のIP:192.168.137.3

> win7だとドライバのインストールに失敗したので下記参照
> このサイトのドライバのインストール以降の説明は混乱しやすいのでドライバのインストールが終わったら
> EV3devの公式サイト手順に戻る
> [https://github.com/ev3dev/ev3dev/wiki/Setting-Up-Windows-USB-Ethernet-Networking](https://github.com/ev3dev/ev3dev/wiki/Setting-Up-Windows-USB-Ethernet-Networking)

## windowsからのファイル共有
[http://www.ev3dev.org/docs/tutorials/setting-up-an-nfs-file-share/](http://www.ev3dev.org/docs/tutorials/setting-up-an-nfs-file-share/)

winNFSd は win7 64bitだと動かず(多分win10も？)
[http://saba-g.jp/wp/2014/02/28/post-1019/](http://saba-g.jp/wp/2014/02/28/post-1019/)

hanewinNFSServerを使う
[http://www.hanewin.net/nfs-e.htm](http://www.hanewin.net/nfs-e.htm)

Exportに以下のように記載し、名前指定する
(名前指定無しだとEv3からのWindowsパスの指定がうまく出来ない、っぽい)
_D:\etrobo\share -public -name:share_

[http://www.mede8erforum.com/index.php?topic=10625.0](http://www.mede8erforum.com/index.php?topic=10625.0)


使ってはいけない
> winNFSd 
> https://sourceforge.net/projects/winnfsd/files/WinNFSd/
> コマンドプロンプト
> winnfsd.exe -id 0 0 -log off D:\etrobo\share


How To Do It - EV3のセクション
systemctl系のコマンドはsudoで
sudoersが登録済みなのかrobotユーザーで使える

/etc/fstab の追記の際、Windows側のパスは、name指定したものを/付で記載。上記だと[/share]となる

後は手順どおり

# おまけ
## [STEP5] Wi-FiでEV3に接続する
[STEP5のネットワーク接続](http://www.ev3dev.org/docs/networking/)の手順は幾つか方法があるが、
Wi-Fiドングルを使用するのが最も簡単。

### 前提
* [Getting Started with ev3dev](http://www.ev3dev.org/docs/getting-started/)のSTEP4まで完了していること
* LinuxをサポートしているWi-Fiドングルを用意すること  
    ※[BUFFALO WLI-UC-GNME](http://www.yodobashi.com/ec/product/100000001002815305/index.html?gad1=&gad2=g&gad3=&gad4=56278881131&gad5=16678046639343076034&gad6=1o1&xfr=pla&gclid=CLmo7taEpNMCFYGWvAod4rUNlQ)で動作確認

### 手順
1. EV3のメニューから`Wireless and Networks`を選択
1. `Wi-Fi`を選択
1. `Start Scan`を選択してアクセスポイントを検索
1. Networksの一覧から目的のアクセスポイントを選択
1. `Connect`を選択
1. パスワードを入力  
    ※左上の物理ボタンが1文字削除
1. 上部のStatus表示が`Status: Online`になったら成功