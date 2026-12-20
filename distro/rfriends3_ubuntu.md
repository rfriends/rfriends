---
title: Ubuntu版rfriends3でラジオ録音
tags: [rfriends3, ubuntu, ラジオ録音]
---

## Ubuntu版rfriends3でラジオ録音    
  
> [!IMPORTANT]  
> PHP2shell脆弱性の対応状況(2026/10/24)  
>  
> sudo apt update  
> sudo apt upgrade -y  
> sudo reboot
    
rfriends2はCLIベースでしたが、rfriends3はCLIに加えてWEBベースで操作が簡単になっています。  
webサーバにlighttpd、ファイル共有にsambaを採用したLinux版です。  
インストールは全自動で行います。  
  
Linux/BSD版は、ディストリビューションにより以下の5つに分かれています。  
  
・（１）[Linux版(Ubuntu/Debian)](rfriends3_core.md) (ubuntu/debian/chrome/android)  
・（２）[Linux版(CentOS Stream)](rfriends3_core2.md) (stream/rocky/Alma)  
・（３）[Linux版(Arch)](rfriends3_core3.md) (arch/Manjaro/Cachy/EndeavourOS)  
・（４）[Linux版(その他)](rfriends3_core4.md) (Alpine/openSUSE/ios)  
・（５）[BSD版](rfriends3_core_bsd.md)  
  
Apache2版を追加しました。(2025/08/15)  
  
![1](https://github.com/user-attachments/assets/38b186a6-e203-43b2-a2d9-27e2d07aae42)
  
初 版　2024/02/23  
第39版　2026/12/21
  
## １．ディストリビューション  

下記のディストリビューションで動作確認しています。  
どのディストリがいいか迷っている方は、**ubuntu24.04** がおすすめです。  
ダウロードサイトは[こちら](download.md)  
  
> [!NOTE]
> ここでは、systemd以外のものをすべてinitと記述しています。 (pgrep -o systemd)  
> 突っ込みどころ満載ですが、お許しください。  
  
|最終確認|判定|ディストロ|Ver.|備考|   
|---|:---:|---|---|---|  
|2025/05/03|✕| Ubuntu (D10)|18|/etc/apt/sources.list<br>を変更<br>動作するがサポート切れ|  
|2025/04/27|✕| Ubuntu (D10)|19|/etc/apt/sources.list<br>を変更<br>動作するがサポート切れ|  
|2025/04/26|△| Ubuntu (D11)|20||  
|2025/04/26|〇| Ubuntu (D12)|22||  
|2025/04/26|◎| Ubuntu (D13)|24||  
|2025/04/26|〇| Ubuntu (D13)|25||  
|2026/04/24|〇| Ubuntu (D13)|26||  
|2026/11/01|〇| Kubuntu (D13)|26.04.1||  
|2026/11/30|〇| Kubuntu (D13)|26.10|new!|  
|2026/05/25|〇| Linux Mint|22.3|ubuntu24.04|  
|2026/12/21|〇| Linux Mint|27|ubuntu26.04|  
|2025/04/26|〇| ZORIN OS|17.3|ubuntu22.04|  
|2025/12/11|〇| ZORIN OS|18|ubuntu24.04|  
|2026/12/13|△| Pop!_OS|26.04|ubuntu26.04<br>uefi,secure boot off|  
  
## ２．インストール準備  
  
以下のことを確認してください。 
  
1) システムを最新にし、アプリを追加する。  
2) 実行するユーザを追加し、管理者権限を付加する。  
3) その他   
  
> [!NOTE]
> ほとんどのディストロでインストール時に2)は設定可能です。  
> すでにユーザ追加済で管理者権限を付加したい場合は、 rootでログインし  
> \# gpasswd -a ユーザ名 sudo  
> その後必ず再起動してください。
  
1) システムを最新にし、アプリを追加する。   
```  
# apt-get update  
# apt-get upgrade -y

# apt-get install sudo vim -y
# apt-get install git -y
```
2) 実行するユーザを追加し、管理者権限を付加する。  
```
# useradd -m -G sudo ユーザ名
# passwd ユーザ名
# chsh -s /bin/bash ユーザ名  
```
3) もし、インストール時にユーザが追加済で、管理者権限がない場合。  
```
# groups ユーザ名
sudoがない場合  
# gpasswd -a ユーザ名 sudo
# または、
方法1）
# usermod -aG sudo ユーザー名
方法2）
# visudo
ユーザー名 ALL=(ALL) ALL
```
再起動が必要かもしれません。  
  
4) 実行shは、install_ubuntu.sh または、install_ubuntu_apache2.sh です。  
  install_ubuntu.sh をおすすめします。    
  
## ３．rfriends3のダウンロードとインストール  
  
### 3.1 ダウンロードとインストール   
      
sshまたはTerminalを開き、sudoが可能なユーザでログインします。  
 
> [!CAUTION]
> 必ず２で確認したユーザでログインしてください。    
  
　ディストリビューション別のrfriends3インストールスクリプト（install_ubuntu.sh）を実行します。  
「１．ディストリビューション」で実行シェルを確認してください。  
 各種ツールがインストールされ、ホームディレクトリにrfriends3ディレクトリが作成されます。  
  
> [!CAUTION]  
> インストールするシステムにすでにSAMBAサーバがインストールされている場合は、  
> それを停止させるか、rfriendsよりSambaをインストールしないでください。  
> export optsamba="off"  
    
```  
$ cd ~/
$ rm -rf rfriends3_core   
$ git clone https://github.com/rfriends/rfriends3_core.git  
$ cd rfriends3_core  
$ sh install_ubuntu.sh
```  
  
これで基本のインストールは完了です。  

### 3.2 ubuntu 26.04 の追加処理  

~~一部、追加処理が必要です。~~  
  
### 3.3 再起動
   
念のため、再起動してください。  
```
$ sudo reboot
```  
  
## ４．rfriends3の実行  
  
以下を入力します。ipコマンドがない場合は、ifconfigを使用してください。  
```  
$ ip -4 -br a | grep -v "127.0.0.1"  
　eth0 UNKNOWN XXX.XXX.XXX.XXX/24  
```  
または  
```  
$ hostname -I  
```  
このIPアドレス（XXX.XXX.XXX.XXX）がwebサーバアドレスです。  
  
ウェブブラウザ（edge,chrome,firefox,...）を起動し、上記で表示されたアドレスにアクセスする。  
  
http://XXX.XXX.XXX.XXX:8000  
  
以下のような画面が出たら成功です。ブラウザはローカル(現在実行中のPC)でもリモート（同一ネットワーク上のPC,MAC,スマホ等）でもOKです。  
  
![2](https://github.com/user-attachments/assets/c4cc72cc-659c-4c29-bbfe-3f4951b9556c)
  
「ヘルプ」「システム更新」でシステムを最新にしてください。   　
詳細な使用方法は、  
https://rfriends.github.io/rfriends/manual/  
を参照してください。    
  
## ５．samba  
  
　windowsの場合、エクスプローラに先ほどのIPアドレス(xxx.xxx.xxx.xxx)を入力すれば、録音ディレクトリにアクセスできます。smbdirというディレクトリが見えると思います。  
  
\\XXX.XXX.XXX.XXX  
  
\\は￥￥です。  
  
スマホからでもファイルマネージャでアクセスできます。  
  
iPhoneの場合、ファイル - 3点リーダー - サーバー接続smb://xxx.xxx.xxx.xxx、ゲストで接続できます。  
  
androidの場合も各種ファイルマネージャで可能です。（ファイルマネージャ＋推奨）  
  
![3](https://github.com/user-attachments/assets/d504cf68-0a3a-4701-92e5-199300647398)  
  
## ６．rfriends3のアンインストール  
  
・デイリー処理のために「設定」->「定期実行」->「登録」をしている場合は、必ず、「設定」->「定期実行」->「取消」をしてください。  
・次にrfriends3フォルダを削除してください。  
・これでアンインストールは終了です。  
  
  

以上  
