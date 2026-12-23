---
title: rfriends3で簡単にラジオ録音
tags: [rfriends3, ラジコ録音, Webブラウザ]
---

<img width="600" height="327" alt="623612934-db0cbaa7-f9df-40ee-9125-cc54103e57f9" src="https://github.com/user-attachments/assets/2923cdb7-98f3-4cc0-9861-7c5b6bdcbd4c" />


  
> [!IMPORTANT]   
> PHP2shell脆弱性の対応状況(2026/10/22)    
> [https://rfriends.github.io/rfriends/manual/faq.html](https://rfriends.github.io/rfriends/manual/faq.html)    
  
### rfriends3の特徴  

* Raspios, Windows, Linux, BSD, macOS, ChromeOS, docker, Termux, Volumio, MoodeAudio 等に対応。  
* 操作がWEBサーバ（Lighttpd）経由で出来、とても簡単になっています。
* PC,MAC,スマホ等WEBブラウザ(chrome,edge,firefox,safari等)が動作するものであれば、操作する端末はなんでも可能です。
* sambaによるファイル共有、従来のsshによるcuiアクセスもできます。

### 録音・予約・再生・聴取機能 
  
* ラジコ、NHKらじるらじる、タイムフリー30、エリアフリー、聞き逃し、ゴガク
* ポッドキャスト（apple, lfr, nhk, jfn, radiko）
* OTTAVA、AFN GO、コミュニティFM (リスラジ -ListenRadio-、JCBA, FM++)
* radiko タイムフリーのaiチャプターに対応。  
   
### rfriends3の操作イメージ         
<img width="400" alt="rfriends3配信アーキテクチャ図" src="https://github.com/user-attachments/assets/4b0deb97-5aeb-4d9b-aeeb-717e7c77714a" />
  
 * [お知らせ](info.md)
 * Xの [@rfriends2017](https://x.com/rfriends2017) をフォローすると、Verupや障害情報が入手できます。  　 
 * ~~[rfriendsに関するコメントはこちらに](comment.md)~~
 * [rfriendsを応援してください](donation.md)
  
初版：2023/07/12  
改版：2026/12/14
    
### １．rfriends3関連のリンク一覧    
 
|#|サイト|説明|
|--:|:--|:------|
|1|[アップデート情報](https://rfriends.github.io/rfriends/ver.html)|rfriends3のアップデート情報|  
|2|[マニュアル](https://rfriends.github.io/rfriends/manual/)|rfriends3のマニュアル|  
|3|[FAQ](https://rfriends.github.io/rfriends/manual/faq.html)|rfriends3に関するよくある質問|  
|4|[技術情報](https://rfriends.github.io/rfriends/tech/)|rfriends3をもっと便利にする技術情報や活用事例|  
|5|[X(twitter）](https://x.com/rfriends2017)|リリース情報、障害情報、TIPSなど|
|6|[掲示板](https://ss1.xrea.com/rf3.s331.xrea.com/wforum/wforum.cgi)|質問、要望、感想など。|
|7|[ブログ](https://rfriends.hatenablog.com/)|hatenaブログでは詳細な技術情報|  
|8|[no+e](https://note.com/rfriends)|no+eではrfriends3関連の紹介記事|
|9|[レスキュー](https://rfriends.github.io/rfriends/manual/rescue.html)|rfriends3システムの起動不可等からの回復|
|10|[リンク](https://rfriends.github.io/rfriends/url.html)|関連WebSite 一覧|
  
### ２．rfriends3の対応機種・OS  
  
rfriends3はいろいろな機種・OSに対応しています。  
下記の**OS部分**をクリックすれば各機種用インストール方法にジャンプできます。  　

#### 2.1 おすすめ 
おすすめをセレクトしました。  
  
|#  |機種        |OS|備考|
|:--:|:------  | :-------------------------------------- |:-----|
| 1| **Linux**     |・[Ubuntu](distro/rfriends3_ubuntu.md)　・[Debian](distro/rfriends3_debian.md)||
| 2| **Windows**   |・[Windows](distro/windows.md)|| 
| 3| **mac**     |・[macOS](distro/macos.md)<br>||
| 5| コンテナ   |・[Docker (Linux, Windows, macOS)](distro/docker.md)<br>・[Proxmox](distro/proxmox.md)||
| 6| ラズベリーパイ  |・[RaspberryPi -image-](distro/raspi_image.md)<br>・[Volumio](distro/volumio.md)　・[moOde audio](distro/moode.md)　|| 
| 7| スマートフォン |・[Termux](distro/termux.md)|**[余ったスマホでラジオ録音](distro/termux.md)** |

#### 2.2 対応機種・OS (全て)    
対応機種、すべてのラインナップです。  
  
|#  |機種        |OS|備考|
|:--:|:------  | :-------------------------------------- |:-----|
| 1| **Linux**     |・[Ubuntu / Mint / Zorin](distro/rfriends3_ubuntu.md)<br>・[Debian](distro/rfriends3_debian.md)<br>・[Stream / Rocky / Alma / Fedora](distro/rfriends3_core2.md)<br>・[arch linux](distro/rfriends3_core3.md)<br>・[Alpine linux](distro/rfriends3_core4.md)<br>・[openSUSE](distro/rfriends3_core4.md)<br>・[slackware](distro/rfriends3_slackware.md)<br><br>・[(easy インストール) Ubuntu 版](tech/33.md)<br>・[(easy インストール) Debian 版](tech/34.md)|Ubuntu,Debianが人気|
| 2| **Windows**   |・[Windows](distro/windows.md)<br>・[WSL](distro/wsl.md)<br>・[WSL-Alpine](distro/wsl-alpine.md)<br>|Windowsユーザはこれ| 
| 3| **mac**     |・[macOS](distro/macos.md)<br>|インテル/シリコン|
| 4| BSD     |・[FreeBSD](distro/rfriends3_core_bsd.md)<br>・[OpenBSD](distro/rfriends3_core_bsd.md)<br>・[NetBSD](distro/rfriends3_core_bsd.md)<br>|地味に対応|
| 5| コンテナ   |・[Docker(Linux,Windows,macOS)](distro/docker.md)<br>・[WSL Containers](distro/wslcontainers.md)<br>・[Apple Container](distro/applecontainer.md)<br>・[LXD/LXC](distro/lxd.md)<br>・[TrueNAS](distro/truenas.md)<br>・[Proxmox](distro/proxmox.md)||
| 6| ラズベリーパイ  |・[RaspberryPi -script-](distro/raspberrypi.md)<br>・[RaspberryPi -image-](distro/raspi_image.md)<br>・[DIetPi -script-](distro/dietpi.md)<br>・[DIetPi -image-](distro/dietpi_image.md)<br>・[Alpine -image-](distro/alpine_image.md)<br><br>・[Volumio](distro/volumio.md)<br>・[moode audio](distro/moode.md)|Raspberry Pi -image-  が簡単<br><br><br><br><br><br>Volumio,MoOdeはおすすめ| 
| 7| スマートフォン |・[Termux](distro/termux.md)<br>・[android linux terminal](distro/rfriends3_core.md)<br>・[UserLAnd](distro/userland.md)|Termux は特にお勧め|
| 8| Chromebook  |・[Linux開発環境](distro/chromeos.md)|| 
| 9| iPhone / iPad |・[iSH Shell](distro/ios.md)|| 
| 10| 仮想（qemu）   |・[Windows](distro/win_qemu.md)<br>・[Linux](distro/linux_qemu.md)<br>・[macOS](distro/macos_qemu.md)<br>||
| 11| 仮想（wasm）   |・[unkernel(CLI)](tech/38.md)||
| 12| Live USB   |・[MX Linux](distro/liveusb.md)|お試しに最適| 

  
> [!NOTE]
> WebサーバはLighttpdが標準ですが、Apache2 にも一部対応しています。  
> 非サポートの場合はビルトインサーバになります。
>   
> 仮想環境の場合、sambaはポート転送設定が必要になります。
  
### ３．rfriends3スクリーンショット  
  
・メインメニュー  
<img width="502" height="565" alt="1" src="https://github.com/user-attachments/assets/acd5a6f8-1025-4607-8da6-61f56935ca68" />  
  
・ラジコ  
<img width="502" height="446" alt="2" src="https://github.com/user-attachments/assets/4587cbeb-1711-4b49-8d9d-5d0ad10dfe5f" />  
  
・タイムフリー  
<img width="502" height="445" alt="3" src="https://github.com/user-attachments/assets/ed52d016-2e73-455b-b1d1-b812ec069c36" />  
  
・ポッドキャスト（選択）  
<img width="502" height="428" alt="4" src="https://github.com/user-attachments/assets/3d690001-34f5-4896-a517-3265fa1a6575" />  
  
・ポッドキャスト  
<img width="502" height="428" alt="5" src="https://github.com/user-attachments/assets/ecd5739f-8189-46ef-a2c7-5f30a68434d1" />  
  
・コミュニティFM(選択）  
<img width="502" height="429" alt="6" src="https://github.com/user-attachments/assets/e18aaffd-04a8-4e64-9179-9071ce7e8884" />  
  
・コミュニティFM  
<img width="502" height="290" alt="7" src="https://github.com/user-attachments/assets/80e2986f-35c6-40a1-af20-bfd064f3ade8" />  
  
・メインメニュー（CUI)  
<img width="502" height="480" alt="8" src="https://github.com/user-attachments/assets/e9360206-6b8f-4a1c-bbad-d428526ce7ed" />  
  
・ギャラリー    
![gallery](https://github.com/user-attachments/assets/fed28352-0636-472e-9015-51abea05e17a)    
  
    
