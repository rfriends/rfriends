---
title: macOS版rrfriends3でラジオ録音
tags: [rfriends3, macos, ラジオ録音]
---

## macOS版rfriends3でラジオ録音   
  
　rfriends3はWEBベースで操作が簡単になっています。 
  
> [!CAUTION]  
> 現在、マック版では、jcba,fm++で局により音切れが発生することがあります。     
  
第4版　2025/01/08 sequoia  
第5版　2025/09/25 chromium  
第6版　2026/03/05 brew 
第7版　2026/07/25 記述修正  
第8版　2026/08/09 lighttpd追加 
  
## １．環境  
  
　以下のバージョンで確認しました。macOSは新規インストールし、何も手を加えない状態でテストを行っています。  
  
・macOS tahoe 26.3.1(確認済)  
・macOS sequoia 15.0 (確認済)  
・macOS sonoma 14.0 (確認済)  
・macOS Ventura 13.4.1  (確認済)  
・Monterey ,Big Sur ,Catalina(未確認)  
  
## ２．Homebrew,Chromium のインストール  

### 2.1 Homebrew のインストール  
  
Homebrew がインストール済の方は、この項を飛ばしてください。  
  
以下を参考にHomebrewをインストールしてください。  

[Homebrewのインストール](homebrew.md)  


### 2.2 Chromium のインストール   

chromiumについて以下を確認してください。  
  
```
% chromium --verison
```
Chromium 142.0.7435.0   
と表示されたら、次にすすんでください。(バージョンは異なります)  

もし、  
「壊れているため開けません。 ゴミ箱に入れる必要があります。」  
と表示された場合、以下を実行してください。  
  
```  
% brew uninstall chromium
% brew install chromium 
% xattr -rc /Applications/Chromium.app
% chromium --version                 
Chromium 142.0.7435.0 
```
  
追記）  
  
もし以下のメッセージが出た場合は、  
  
```  
Error: chromium: Cask 'chromium' has been disabled because it does not pass the macOS Gatekeeper check! It was disabled on 2026-09-01.  
```
  
これは、Homebrew が Chromium の Cask を 2026年9月1日付で無効化したために発生しているエラーです。  
Homebrew公式の修正を待ってみてください。  
  
なお、Chromiumがインストールされていなくても、一部の機能が使えないだけで、rfriends3は実行可能です。  
  
## ３．rfriends_macos.gitのダウンロード  
  
Terminalを開き、以下を入力します。  
```  
% cd ~/  
% brew install git  
% rm -rf rfriends_macos  
% git clone https://github.com/rfriends/rfriends_macos.git  
```  
## ４．rfriends3のインストール  
  
以下を入力し、インストールを行う。各種ツールがインストールされ、ホームディレクトリにrfriends3ディレクトリが作成される。  
```  
% cd ~/rfriends_macos  
% sh rfriends_macos.sh  
```  
  
これでインストールは完了です。  
  
## ５．lighttpdウェブサーバのインストール  
  
> [!NOTE]  
> シリコンMACでも動作するようにしました。  
> 動作した、しないの一言でもいいので、掲示板等にコメントいただければ幸いです。  
  
・ビルトインウェブサーバーを動作させているターミナルでctrl+cを入力し、停止させる。  
・以下を入力し、lighttpdをインストールする。  
  
```  
% cd ~/rfriends_macos  
% sh lighttpd_install.sh  
```  
## ６．rfriends3の実行  
```  
% ip a | grep "inet " | grep -v "127.0.0.1"  
```  
を入力してIPアドレスを知る。  
  
ウェブブラウザ（Safari,chrome,firefox,...）を起動し、アドレスに  
  
IPアドレス:8000  
  
と入力。以下のような画面が出たら成功です。  
  
![1](https://github.com/user-attachments/assets/a4ff3cfb-98b5-48e5-97d2-4d3525e6b4e9)  
   
「ヘルプ」「システム更新」でシステムを最新にしてください。  
  
## ７．rfriends3のアンインストール  
  
 デイリー処理設定をしている場合は、必ず、「設定」->「デイリー処理」->「取消」をしてください。  
 録音データは必要であれば別のところに保存してください。  
 rfriends3フォルダを削除してください。  
 アンインストールは終了です。  
  
以上  

