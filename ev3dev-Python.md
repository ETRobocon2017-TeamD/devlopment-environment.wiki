ホストPC:Win7 64bit

[http://etrobocon.github.io/etroboEV3/](http://etrobocon.github.io/etroboEV3/)

[https://github.com/ETrobocon/etroboEV3/wiki](https://github.com/ETrobocon/etroboEV3/wiki)

[http://www.ev3dev.org/docs/getting-started/](http://www.ev3dev.org/docs/getting-started/)
このサイトの手順に従います
[Download for LEGO MindStorms EV3]でダウンロード

[https://etcher.io/](https://etcher.io/)
からイメージ焼きツール

イメージを焼いた後SDさして起動
起動確認

[http://www.ev3dev.org/docs/tutorials/connecting-to-the-internet-via-usb/](http://www.ev3dev.org/docs/tutorials/connecting-to-the-internet-via-usb/)
でUSB経由のネットワーク接続
構築時の環境ではwindowsの共有IP:192.168.137.1
EV3のIP:192.168.137.3

win7だとドライバのインストールに失敗したので下記参照（※Win10では問題なかった）
このサイトのドライバのインストール以降の説明は混乱しやすいのでドライバのインストールが終わったら
EV3devの公式サイト手順に戻る
[https://github.com/ev3dev/ev3dev/wiki/Setting-Up-Windows-USB-Ethernet-Networking](https://github.com/ev3dev/ev3dev/wiki/Setting-Up-Windows-USB-Ethernet-Networking)

teratermでEV3(192.168.137.3)に接続
ID:robot
pass:maker


windowsからのファイル共有
[http://www.ev3dev.org/docs/tutorials/setting-up-an-nfs-file-share/](http://www.ev3dev.org/docs/tutorials/setting-up-an-nfs-file-share/)

winNFSd は win7 64bitだと動かず(多分win10も？)
[http://saba-g.jp/wp/2014/02/28/post-1019/](http://saba-g.jp/wp/2014/02/28/post-1019/)

hanewinNFSServerを使う
[http://www.hanewin.net/nfs-e.htm](http://www.hanewin.net/nfs-e.htm)

Exportに以下のように記載し、名前指定する
(名前指定無しだとEv3からのWindowsパスの指定がうまく出来ない、っぽい)
_D:\DynaSystem\etrobo\share -public -name:share_

[http://www.mede8erforum.com/index.php?topic=10625.0](http://www.mede8erforum.com/index.php?topic=10625.0)


使ってはいけない
> winNFSd 
> https://sourceforge.net/projects/winnfsd/files/WinNFSd/
> コマンドプロンプト
> winnfsd.exe -id 0 0 -log off D:\DynaSystem\etrobo\share


How To Do It - EV3のセクション
systemctl系のコマンドはsudoで
sudoersが登録済みなのかrobotユーザーで使える

/etc/fstab の追記の際、Windows側のパスは、name指定したものを/付で記載。上記だと[/share]となる

後は手順どおり
