---
title: rfriends3のFAQ
tags: [rfriends3, FAQ]
---

## FAQ一覧    
以下に掲示板等での質問を元にFAQを追加していきます。    
  

### *** PHP2shell脆弱性が問題になっていますが、大丈夫でしょうか？(2026/10/22)  
  
rfriends3は家庭内で使用することが前提のため、あまり心配する必要はありません。  
具体的なPHP2shell対策は、それぞれのシステムでソフトウエアを最新に更新、再起動することです。  
これにより、対策済のPHPに更新されます。  
  
１．Linux系  
[ubuntu](https://ubuntu.com/blog/php2shell-vulnerability-fixes-available?utm_source=chatgpt.com)  
  
1) cui  
sudo apt update && sudo apt upgrade -y  
  
2) gui  
「ソフトウエアアップデータ」を実行  
  
２．Windows  
新規、対策済  
既存、バイナリアップデート  
[windows](https://rfriends.github.io/rfriends/distro/windows.html)  
  
３．macOS  
brew update  
brew upgrade  
  
<hr>
  
### 096 mx linuxを使っていますが同一LAN内なのに他PCからrfriends3にアクセスできません。　　
mx linux自身なら、localhost:8000,IP address:8000でアクセスできます。  

初期時はファイヤオールが有効になっているためです。  
  
```  
$ sudo ufw status verbose

Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip
```  
ポート8000を許可してください。  

```  
$ sudo ufw allow 8000

Rule added
Rule added (v6)
```  
  
### 095 ffmpeg 9 を使用していますが、録音できません。　　
  
1.6.8-b6以降で対応しました。    
  
### 094 コミュニティFMで、放送中の番組が表示されない局があります(1.6.8-b10)。　　
  
現在、OTTAVA,リスラジ,JCBAに対応しています。  
ただし、JCBAの一部の局は番組表が提供されていません。  
JCBA のサイトでも表示されないと思います。確認してみてください。   
例 : https://www.jcbasimul.com/radionanami  
  
### 093 ラズパイで、radiko podcast のエピソードが20件しか一覧に表示されません(1.6.8-b10)。　　
  
OSが古いと20件までとなります。  
確実なのはbookworm以降を使用してください。次ページが表示されるようになります。  
または、apple podcast等で同じ番組があれば、そちらを選択してください。  
  
### 092 ラズパイzeroで、timefreeの聴取が開始まで異様に時間がかかる。　　
  
timefreeではradikoとのやり取りの関係から、データ取得に時間がかかるため、非力なマシンでは開始までに時間がかかってしまいます。 
また、使用しているmicroSDの性能が遅い場合も関係があります。  
  
2時間番組等は、一旦録音して再生することをお勧めします。 
  
### 091 Ubuntu 26.04でapache2の場合、read only filesystemエラーが出る。  
  
ユーザをhogehogeとすると  
  
```  
$ sudo systemctl edit apache2  
[Service]  
ReadWritePaths=/var/log/apache2 /home/hogehoge/rfriends3 /home/hogehoge/smbdir /home/hogehoge/tmp  
  
$ sudo systemctl restart apache2  
```  
  
なお、2026/11/30以降、新規インストールする場合は自動で行うため不要になりました。  
  
### 090 NHKらじるで、同じ番組なのにリアルタイムと聞き逃しでファイルのサイズが違う。   
  
NHKらじるでは、現在（2026/11）、以下で配信されているため、サイズが約2倍違います。  
リアルタイム : 92KBPS 48,000kHz  
聞き逃し     : 46KBPS 24,000kHz  
  
その結果、リアルタイムのほうが音質もよくなっています。  
  
### 089 ラジコの番組を録音したいけれど、24時間PCを稼働できない。  
  
方法1）タイムフリーを手動で録音する。  
・タイムフリーキーワードに録音したい番組を設定する。  
・タイムフリー一括録音を任意の時間に実行する。  
  
方法2）定期実行でタイムフリーのみ録音する。  
・タイムフリーキーワードに録音したい番組を設定する。  
・ラジコの予約はOFFにする。  
・定期実行をONにする。  
  
タイムフリーに関する注意点としては、  
・人生相談は配信されていない。  
・臨時番組等で配信されない番組がある。  
・不規則発言等で配信されない場合がある。  
  
### 088 放送中一覧の表示日数を変更したい。もっと簡単な設定方法はありませんか  
  
Ver.1.6.6eで、ラジコ、らじるの放送中表示日数を簡単に変えられるようにしました。  
<img width="450" height="328" alt="new_1" src="https://github.com/user-attachments/assets/7a6d5c5d-2ed8-4d3f-bd8e-ecf888b30ee3" />  
  
### 087 Ver.1.6.6にしたら、放送中一覧の表示が遅くなりました。  
  
表示日数を2日から8日に変更しているためです。 
  
設定 - パラメータ - 編集  
  
450行あたり  
radiko_reserve_now2 = 2  
515行あたり  
radiru_reserve_now2 = 2  
  
に変更して試してみてください。  
  
### 086 macOSでJCBA,FM++を聴取すると、30秒くらいで音が途切れます。聴取（サーバ）は問題ありません。    
  
これは、MACの問題です。  
JCBA,FM++を聴取したい場合は、Apple Containerを試してみてください。  
ただし、聴取はできますが、聴取（サーバ）は不可になります。  
[Apple Container](https://rfriends.github.io/rfriends/distro/applecontainer.html)  
  
Apple Containerのほうが簡単ですが、通常のDockerでもかまいません。    
[Docker](https://rfriends.github.io/rfriends/distro/docker.html)  
  
rfriends3の macOS qemu版でラジオ録音 もおすすめ  
[qemu](https://rfriends.github.io/rfriends/distro/macos_qemu.html)  
    
### 085 radiko podcastで検索を実行すると、関係ない番組が表示される。  

想像ですが、タイトル以外に、エピソード等で番組が選択されているようです。  
  
https://radiko.jp/  
で同じキーワードで検索してみてください。  
同様の結果が得られると思います。  
  
### 084 Windows で「組織のセキュリティポリシーによって非認証のゲスト アクセスがブロックされている」と表示され共有フォルダにアクセスできない。  
  
「065 sambaにアクセスできない。」 で既出ですので、参照してください。  
  
なお、Windows homeエディションではgpeditが使えないので、  
「管理者として実行」したコマンドプロンプト、またはWindowsターミナルで以下を実行してください。  
  
```  
reg add "HKLM\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters" /v AllowInsecureGuestAuth /t REG_DWORD /d 1 /f  
reg add "HKLM\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters" /v RequireSecuritySignature /t REG_DWORD /d 0 /f  
```  
  
### 083 Ubuntu26.04でOSのソフトウエア更新をおこなったら、以下のようなエラーが出た。  
  
```  
update.go:193: cannot change mount namespace according to change mount (/var/lib/snapd/hostfs/usr/local/share/doc /usr/local/share/doc none bind,ro 0 0):  
cannot write to "/var/lib/snapd/hostfs/usr/local/share/doc"   
because it would affect the host in "/var/lib/snapd"  
```  
これはsnapが更新されたためで、snapの仕様が原因です。  
同じ処理を2度行ったらエラーは消えるはずです。  
  
どうしても消えない場合は、以下のディレクトリを作成してください。  
  
```  
$ sudo mkdir -p /usr/local/share/doc  
$ sudo chmod 755 /usr/local/share/doc  
```  
  
### 082 録音済み再生のボタンの意味は？  
  
<img width="421" height="151" alt="HUUC3GvaQAAZFdo" src="https://github.com/user-attachments/assets/79781a40-f1f3-4486-b10f-fb501751b5d1" />  
  
各秒数は、設定 - パラメータ(345行あたり)で変更可能です。  
audio_chapter_sec = 300  
audio_skip_back_sec = 5  
audio_skip_fwd_sec = 10  
  
### 081 コミュニティFMを再生しても音が出ません。  
  
可能性としては、休止中、閉局、が考えられます。   
また、放送時間が22時までというところも結構あります。  
ホームページを確認してみてください。  
  
<img width="413" height="259" alt="HVQfyzrbkAAvkG-" src="https://github.com/user-attachments/assets/c10893fa-0a8b-494f-b4c9-10f14f2e4134" />  
      
### 080 ウェブラジオの予約録音ができなくなった。  
  
プラットフォーム（リスラジ、JCBA、FM++）が変更された可能性があります。  
まずは、rfriends3を最新に更新してください。  
プラットフォームが変更になっている場合は  
一旦現在の予約を削除し、再予約してください。  
  
例えば、「FMりべーる」は2026/06/25から  
リスラジ -> JCBA に変更になっています。  
  
ウェブラジオ - 予約 - 編集 で一旦「FMりべーる」の予約を削除し  
新たに、JCBA で予約しなおしてください。  
  
### 079 チャプターありとなっているのにチャプターが表示されません。  
  
一部のニュース番組等で、チャプターが一つのものがあります。  
この場合、実質チャプターなしになります。  
  
 例）JORF_ラジオ日本ニュース・天気予報  
 ```
  Chapters:
    Chapter #0:0: start 0.000000, end 593.720000
      Metadata:
        title           : ニュース・天気予報：米中首脳会談から台風被害、関東の雨予報まで
```
  
### 078 VLCで再生したとき、違うアートワークが表示されます。  
  
vlcが違うアートワークをキャッシュで保持しているためです。  
他のプレーヤで正しく表示されるか試してください。  
  
安全なやり方は、vlcの再インストールです。  
アンインストール時にキャッシュをクリアするを選択してください。  
  
### 077 メール設定をしたのですが、最近rfriendsからのメールが来なくなりました。  
  
いつの間にか、メールを許可しないに変更されているようです。  
yahooメールの右上の歯車をクリックして、POP,SMTP両方を利用するにして保存。  
その後、テストメールを実行して、メールが来ることを確認してください。  
  
<img width="680" height="589" alt="HRZQUd7bkAAMWgT" src="https://github.com/user-attachments/assets/c9333ae6-7e49-4c82-9a95-5c1feb153ecc" />  
  
### 076 WebRadioを聴こうとしているんですが、音が途切れます。 
  
他の局も同様ですか?  
その局にかぎって、音が途切れるのであれば、それはその局の問題です。   
その局の設備が古い、回線が細い等の可能性があります。  
他の局を聴いてみてください。  
  
### 075 WebRadioを聴こうとしているんですが、音が出ません。 
  
真夜中に聴いていませんか?  
局によっては24H放送ではなく、夜中は放送を停止しています。  
その際は、無音放送になります。  
他の局を聴いてみてください。  
     
### 074 JCBAの聴取（サーバ）はできるけれど、聴取ができない。    
  
WEB サーバーがlighttpd の場合、lighttpd.confの末尾に以下を付け加え再起動してください。  
Linux : /etc/lighttpd/lighttpd.conf
```  
server.stream-response-body = 1  
```
    
### 073 予約録音の代わりに予約再生がしたい。    
  
timerec予約の最後に
,play
を追加してください。  
radiko, radiru, webradioで有効です。(1.5.0c以降)    
  
### 072 Linux版の聴取（サーバ）で音が出ない。  
  
実行ユーザのグループにaudioを追加してみてください。  
  
  
### 071 debian 13(trixie)上のrfriends3にWindowsからsambaアクセスすると フォルダの更新が遅い、または更新されない。  
  
sambaのバージョンが4.22以降の場合に発生します。  
```  
Debian 13(trixie)  
$ samba -V  
Version 4.22.8-Debian-4.22.8+dfsg-0+deb13u1  
  
Ubuntu 26.04  
$ smbd -V  
Version 4.23.6-Ubuntu-4.23.6+dfsg-1ubuntu2   
```  
  
サーバー上で、/etc/samba/smb.confを修正してください。  
[global] セクションの直下にoplocks = noを挿入。  
  
```  
$ sudo vi /etc/samba/smb.conf  
[global]  
oplocks = no  
```  
その後  
```  
$ sudo systemctl restart smbd  
```  
  
### 070 raspberry pi zero ではpodcastで9件以上の表示ができません。  
  
raspberry pi zero はarmhfというCPUを使っており、 
Chromiumブラウザが必要とするNEON 命令を持っていないためです。  
  
ターミナルで、以下を実行すると、以下のようなメッセージが出ると思います。  
  
```  
$ chromium --version  
The hardware on this system lacks support for NEON SIMD extensions.  
We now require NEON or equivalent architecture extensions on ARM-based  
machines. See https://lists.debian.org/debian-devel/2023/09/msg00175.html  
for more information.  
```  
  
### 069 updateでSSL エラーが出ます。   
      
rfriends3/script/update  
をメモ帳などのエディタで開いて  
  
先頭の  
https://ss1.xrea.com/rfriends.s324.xrea.com/  
を  
http://rfriends.s324.xrea.com/  
に変更して保存。   
   
### 068 radikoの地域が居住地と違うんですが。   
      
このFAQの中に同様の質問があります。「地域」で検索してください。  
なお、以下のページから地域判定の修正依頼が可能です。  
[地域判定について](https://radiko.jp/contact3)  　
  
### 067 同時予約数が制限を超えているため録音予約できません  
  
radiko、radiruの予約で、上記メッセージが出て予約できません。  
  
標準では同一時間帯４までとなっています。  
この数を大きくすれば予約できるようになります。(reserve_limit)  
  
ただし、非力なマシンで大きくしすぎると録音失敗の確率が上がります。  
  
```   
設定パラメータ編集（187行 近辺）  
[reserve]  
;; 同一時間帯の最大予約数  
;; 3 の時  
;; 01:00 - 03:00 OK  
;; 01:00 - 02:00 OK  
;; 01:00 - 03:00 OK  
;; 00:00 - 01:30 予約されません(予約数4になるため)  
;; 02:00 - 03:00 OK(02:00 は重なっていないため)  
;; -------------------------------------  
;; 1 - 20  
reserve_limit = 4  
```
  
### 066 録音するファイルのビットレートが 48kbps になっているのですが  
  
ビットレートをあげて高音質にできませんか？  

現在、ラジコが48K、らじるが96Kで配信されており、受信したものを加工せずにそのまま保存しております。  
デジタルデータですので、ビットレートをあげても劣化するだけでメリットはありません。  
  
### 065 sambaにアクセスできない。  
  
Windows11を24H2/25H2更新後、sambaアクセスを行うと  
「組織のセキュリティポリシーによって非認証のゲストアクセスがブロックされているため  
この共有フォルダーにアクセスできません」と表示される場合があります。  
  
グループポリシーエディタで  
「安全でないゲストログオンを有効にする」  
とアクセスできるようになります。  
  
詳細は、以下が参考になります。  
[大塚商会](https://faq.mypage.otsuka-shokai.co.jp/app/answers/detail/a_id/320005/~/%5Bwindows11%5D-24h2%E6%9B%B4%E6%96%B0%E5%BE%8C%E3%80%8C%E7%B5%84%E7%B9%94%E3%81%AE%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3%E3%83%9D%E3%83%AA%E3%82%B7%E3%83%BC%E3%81%AB%E3%82%88%E3%81%A3%E3%81%A6%E9%9D%9E%E8%AA%8D%E8%A8%BC%E3%81%AE%E3%82%B2%E3%82%B9%E3%83%88-%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E3%81%8C%E3%83%96%E3%83%AD%E3%83%83%E3%82%AF%E3%81%95%E3%82%8C%E3%81%A6%E3%81%84%E3%82%8B%E3%80%8D%E3%81%A8%E8%A1%A8%E7%A4%BA%E3%81%95%E3%82%8C%E5%85%B1%E6%9C%89%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%81%AB%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E3%81%A7%E3%81%8D%E3%81%AA%E3%81%84)  
  

### 064 ブラウザでrfriends3にアクセスするとファイルがダウンロードされる。  
  
もし、Chromeで発生しているなら、edgeで試してみてください。（またはその逆）  
別のブラウザでは正常なら、ブラウザの閲覧履歴、キャッシュをクリアしてみてください。  
  
### 063 radiko/radiruのリアルタイム録音で、開始が遅いまたは最後が切れているんですが？
  
ストリームの遅れ調整が必要です。  
以下の調整を行ってみてください。  
  
radikoの遅延パラメータの調整方法  
https://rfriends.github.io/rfriends/tech/20.html  
    
### 062 rfriendsのタグで2025/12/29の番組のトラック番号(週番号)が１になっているんですが？

週番号の考え方はISO8601に規定されています。  
・1週間は月曜から日曜  
・1/4を含む週が第1週  
・2026/1/4は日曜  
  
よって、2026年の第1週は2025/12/29-2026/1/4となります。  
  
### 061 volumio+rfriendsで聴取（サーバ）で音量調節ができません。  
まず、volumioのwebradio再生で音量調節ができるか確認してください。  
  
できない場合、  
音量オプション - ミキサータイプをソフトウエアに設定してください。    
その場合、rfriendsは  
設定 - パラメータ - 編集  
audio_type 0  
に設定してください。  
  
### 060 Raspberry PiでOS別管理機能でこの機能は使用できませんと表示されます。  
  
この機能はraspberry pi (raspios) 専用です。  
この機能は使用できません。  
と表示されます。  
  
以下を確認してください。  
```  
$ cat /proc/device-tree/model  
Raspberry Pi XXXX .....  
  
$ command -v raspi-config  
/usr/bin/raspi-config  
```   
機種がRaspberry Piでraspi-configがあることを条件としています。  
  
### 059 Raspberry PiですがWifiが途切れます。  
  
Power Managementがonの場合、offにしてみてください。     
  
```
$ iwconfig
  
wlan0     IEEE 802.11  ESSID:"********"  
Power Management:on  
```
Power Management:onの場合、
```  
$ sudo iwconfig wlan0 power off  
または  
$ sudo iw dev wlan0 set power_save off  
```  
  
あとよくあるのが、WiFiルータのパケット詰まりです。  
WiFiルータを再起動してみてください。  
  
これで途切れるのが解消しても再発するようでしたら、  
WiFiルータの設定を見直したほうが良いと思います。  
古い機種の場合、買い替えも検討してください。  
  
### 058 アップデートできません。  
  
「アップデートファイルの内容が正しくありません。」  
と表示されます。  
  
Linux系の場合、p7zip-fullまたはp7zip-pluginsをインストールしてください。    
Debianなら  
```
$ sudo apt install p7zip-full   
```
stream系なら  
```
$ sudo dnf p7zip-plugins   
```  
  
### 057 Apple podcastでは、ニッポン放送の分で最新回しか聞けないものがあるのですが。
  
ニッポン放送podcastをためしてみてください。（FAQ 042）  
  
### 056 ラジオNIKKEI第1が聴けないのはどうしてですか？  
  
無効放送局に入っているためです。  
最新版では修正していますが、以前のバージョンを入手した方は手動で修正が必要です。  
キーワード　－　放送局でRN1をコメントアウト、またはその行を削除してください。  
RN1 -> #RN1  
  
![rn1](https://github.com/user-attachments/assets/12c16dde-d87e-49bd-8723-0f42507760af)  
  
### 055 タイムフリーで番組を再生していると、「大変申し訳ありませんが、現在お聞きいただいているこの番組は、配信を停止しております。ご了承ください。」というメッセージが流れます。  
  
これは、放送局が配信を行っていない場合、生放送中に問題発言があった場合、タレントが配信を希望していない場合などに、このメッセージが流れます。  
  
### 054 RaspberryPi でラジコを再生していると音が途切れます。  
  
POWER LED(赤)が点滅していませんか？  
電源不足ですので、ACアダプタを交換してみてください。  
POWER LED がない機種の場合もACアダプタを確認してみてください。  
  
### 053 RaspberryPi イメージを使用してSSHアクセスしましたがID/PASSWDがわかりません。  

rpi/rfriendsです。　　
  
### 052 ブラウザの表示が大きく表示が欠けます。  

ブラウザのキャッシュをクリアしてみてください。   
またChromeでしたら、ユーザ補助機能のズームが100%以上になっていませんか？  
  
### 051 raspberry pi zeroで最近、動作が重くなったのですが。  
  
録音をしていないときに、raspberry piを再起動してみてください。  
SWAPをクリアする方法もありますが、一番確実な方法は再起動です。  
  
### 050 以下のよう表示されているボタンがありますが、どういう意味でしょうか？  
  
![kw](https://github.com/user-attachments/assets/2b5ee875-dc9b-44d2-b45d-b45e4cebe6dd)
  
これは複数選択が可能という意味です。  
PCの場合、ctrl+選択、shift+選択、で操作できます。  

### 049 radikoやradiruの番組予約が2日間しか表示されません。  
  
設定 - パラメータ - 編集  
radiko_reserve_now = 2  
radiru_reserve_now = 2  
  
2 -> 7 に変更すれば１週間表示されます。  
ただし非力なマシンでは表示が遅くなります。  
  
### 048 RaspberryPi image で起動させたのですがIPアドレスがわかりません。  
  
1) Raspberry PiのLED が点滅していないことを確認します。  
2) Raspberry Piの電源をOFFにします。  
3) microSDを取り出しPC(windows,Linux,macOS)に接続します。  
4) /boot/IPaddress.txtを開きます。  
5) 以下のように表示されます。  
  
    192.168.1.70 2404:7a81:4441:a300:f05c:8a93:be51:34e2  <-- IPアドレス  
    Sat 31 May 06:13:57 JST 2025  <-- 起動日時  
  
6) 表示されない場合はwifi設定がうまくいっていません。  
  
### 047 ログファイルが3日で消えてしまいます。
設定 - パラメータで、log_lifetimeの値を変更してください。  
初期値は3日になっています。  
  
;  古いログを削除（cleanup処理時に実行）  
;　ログの保存期間（0-366日）　0は削除なし  
log_lifetime = 3  
  
### 046 rfriendsにアクセスするときにユーザ認証を行いたいのですが。（Linux）  
  
以下を参照して追加してください。  
[rfriendsのWebサーバ(lighttpd)にユーザ認証を追加する](https://rfriends.hatenablog.com/entry/2024/04/19/213953)  
  
### 045 rfriendsにアクセスするときにユーザ認証を行いたいのですが。（Windows）  
  
現在、Windows版はビルトインサーバで動作しているので、ユーザ認証はできません。  
WSL+Linux版を使用してください。  
  
### 044 聴取と聴取（サーバ）の違いは？    
聴取はブラウザを実行しているマシンからブラウザ経由で音が出ます。  
聴取（サーバ）はrfriends3を実行しているマシンのサウンド出力から音が出ます。  
  
### 043 windowsでビルトインサーバを実行すると、VCRUNTIME140.DLLが見つからないと出ます。  
https://answers.microsoft.com/ja-jp/windows/forum/all/vcruntime140dll%E3%81%8C%E8%A6%8B%E3%81%A4/10ae9cb5-1acc-40f9-980f-88a402332ef1  
x64: vc_redist.x64.exe - https://aka.ms/vs/16/release/vc_redist.x64.exe
をインストールしてください。  
  
### 042 ニッポン放送のポッドキャストが最新回しか聞けなくなりました。  
2025/03/31からapplepodcasts等では最新回のみの配信に変更されました。  
ニッポン放送のサイトでは全部の回が聞けます。  
  
### 041 line notifyの通知が来なくなりました。  
line notifyは2025/03/31でサービスが終了しています。  
メール通知をご利用ください。  
  
### 040 updateをしたら画面がメニュー以外真っ白になりました。  
レスキュー操作を行ってください。  
[レスキュー](https://rfriends.github.io/rfriends/manual/rescue.html)  
  
### 039 番組を複数選択したいのですが。  
全選択　ctrl+a  
任意複数選択　ctrl+マウスクリック  
範囲選択　shift+マウスクリック  
  
### 038 radikoの地域が居住地と違うんですが。    
このFAQの中に同様の質問があります。「地域」で検索してください。  
なお、以下のページから地域判定の修正依頼が可能です。  
[地域判定について](https://radiko.jp/contact3)
    
### 037 以下のようなメッセージが表示されます。  
Warning: file_get_contents(): SSL operation failed with code 1. OpenSSL Error messages: error:1416F086   
これはSSLの証明書が古くなっている可能性があります。  
rfriends3のバージョンを1.1.5-alfa13以降に更新してください。  
  
### 036 RaspberryPiでの動作が重いのですが。    
SWAP領域を限界まで使い切っている可能性があります。(コマンド free で確認)  
一番確実な方法はRaspberryPiを再起動してみてください。  
[管理] - [メンテナンス] -[ラズパイ専用] - 再起動  
  
### 035 定期実行を編集して保存しても元に戻ってしまいます。  
最後に空行を追加して保存してください。
  
### 034 RaspberryPiで聴取（サーバ）を選択しても音が出ないのですが。  
管理-メンテナンス-ラズパイ専用-audio選択、で出力先を選択してください。  
  
![audio](https://github.com/user-attachments/assets/ac7326c2-b76b-46a2-9a8e-fae4238a7970)  
  
### 033 Webアクセスすると、access denied!と表示されます。  
redhat系の場合、SELinuxが有効の場合に発生します。  
SELinuxを無効にしてください。  
  
### 032 rfriendsのサイトにアクセスできません。  
httpsでアクセスしていませんか？  
httpでアクセスしてください。  
  
### 031 Windows11 24H2にするとsambaサーバにアクセスできなくなりました。  
Windows11 24H2にするとセキュリティが厳しくなりrfriends3のsambaサーバにゲストアクセスできなくなります。  
  
以下のサイトを参考に対処してください。  
  
[Windows 11 24H2でNASにアクセスできない場合の対処方法](https://www.iodata.jp/support/qanda/answer/s33570.htm)  
   
### 030 ラジコのエリアフリーには対応していますか？  
対応しています。ラジコプレミアムの契約が必要です。  
  
### 029 ラジコのタイムフリー30には対応していますか？  
~~対応していません。~~  
1.2.6より対応しました。
   
### 028 帯番組の特定の曜日だけ録音したいのですが  
キーワードに曜日を指定(sun-sat) できます。  
  
例：オールナイトニッポンmusic10木曜日の渡辺満里奈さん。  
music10,thu  
  
### 027 パラメータを変えたいのに探すのが面倒なのですが  
設定 - パラメータ - 編集  
  
ctrl+fで”[radiko]”  
ctrl+fで”[timefree]”  
ctrl+fで”バックアップ”  
などと入力すると、一気にジャンプできて便利です。    
  
### 026 「深夜便」という番組はNHKのr1,r3で同時放送されますが、１つだけ録音したい場合は？  
キーワードを  
+深夜便,r1  
にすればできます。  
  
### 025 タイムフリーでラジコのキーワードがヒットするのですが  
設定 - パラメータ - 編集で  
  
; タイムフリー用キーワード  
;  
; 1: [timefree][common]  
; 0: [timefree][radiko][common]  
;  
timefree_keyword_type = 1  
とすればOKです。  
  
### 024 PCを24時間稼働させられないのですが  
設定 - 定期処理 - 取消  
設定 - パラメータ - 設定で予約をオフ  
  
sch_rsv_radiko = "off"  
sch_rsv_radiru = "off"  
  
管理 - デイリー処理  
を１回以上/日手動で行ってください  
  
### 023 いつの間にかラジコの録音ファイルが消えるのですが  
設定 - パラメータ - 編集で  
timefree_radiko_del = 1  
にしていると、タイムフリーの録音時に同一ファイルがradiko側に存在する場合、radiko側のファイルを削除します。  
  
らじる聞き逃しの場合は、  
radiru_vod_radiru_del = 1  
  
消したくない場合はこれらを0に設定してください。  
  
### 022 エリアフリーでホームエリアを特定の県にしたいのですが  
初期設定ではホームエリアは居住地に自動設定されます。  
特定の県にしたい場合は、  
キーワード - ラジコ - エリアフリーで例えば東京なら  
  
:premium_main_station  
JP13  
  
としてください。  
  
### 021 ブラウザの文字が小さくて読みにくいのですが  
PCの場合、CTRL+で大きく、CTRL-で小さくできます。    
  
### 020 webdavは便利ですが大量のデータのやり取りがしたい場合はどうしたらいいですか？  
  
１．sshアクセスができることを確認。  
２．FileZilla等のファイル転送ソフトでsftpを使ってアクセス。  
  
### 019 PCがスリープしてしまい録音できません。  
電源とスリープの設定（特に詳細）を見直してください。  
  
・スリープ時間  
・休止時間（できればしない）  
・ディープスリープ時間（しない）  
・スリープ解除タイマの許可（する）  
  
よくわからない場合はスリープ時間を3時間（大抵の番組が2時間くらいなので）、スリープ解除タイマの許可をする、くらいを最低設定してください。  
  
24時間稼働PCだと問題ないのですが。  
  
### 018 rfriendsを複数動かしたいのですが。  
最新のものを動かしたいが安定版も残したいという場合、  
  
１）インストールアドレスを変える  
1つ目をc:\rfriends2 2つ目を c:\rfriends2dev というようにする。  
  
２）パラメータ編集でヘッダ・キュー番号を変える  
Windowsの場合、1つ目をRfriends3 、2つ目を Rfriends3dev というようにする。  
Linuxの場合、1つ目をc 、2つ目を e というようにする。  
  
この2つを変えないと正常に動作しません。  
  
### 017 メニュープログラムを複数動かしても大丈夫ですか？  
メニュープログラムは1つのインストールに対して１つのみ動作させるようにしてください。  
  
### 016 タイムフリーでエラーが発生しているのに正常に録音されているのですが。  
タイムフリーの録音でエラーが発生した場合、すべての録音終了後エラー分を再実行するようにしています。2度目の実行で成功しているものと思われます。詳しくはlogファイルを見てください。また、それでも成功していない録音がある場合は、[3-2]を実行してみてください。  
  
### 015 画面が文字化けします。(Windows)  
「ファイル名を指定して実行」でcmdと入力し、コマンドプロンプトを実行する。既定値-フォントがラスターフォントなら、MSゴシックに変更する。これで文字化けは治るはずです。  
  
### 014 ２４時間稼働できるパソコンがありません。  
最も簡単な方法は、Raspbery Pi Zero Wを使用することです。消費電力も少ないためおすすめです。ACアダプタ等を手持ちのもので流用すれば２０００円程度でそろいます。全部新規で買っても４０００円くらいです。  
  
### 013 ツールはどこから入手すればいいですか。  
Windows版は以下の通りです。  
  
```  
Tera Term  
teraterm-4.104.exe  
teraterm-4.104.zip  
https://ja.osdn.net/projects/ttssh2/releases/  
  
FileZilla  
FileZilla_3.38.1_win32-setup.exe  
FileZilla_3.38.1_win32.zip  
FileZilla_3.38.1_win64-setup.exe  
FileZilla_3.38.1_win64.zip  
https://ja.osdn.net/projects/filezilla/releases/  
  
Win32DiskImager  
Win32DiskImager-1.0.0-binary.zip  
win32diskimager-1.0.0-install.exe  
https://ja.osdn.net/projects/sfnet_win32diskimager/releases/  
  
Advanced IP Scanner  
Advanced IP Scanner - ダウンロード無料のネットワークスキャナー  
Advanced IP Scannerはすべてのネットワークデバイスを表示し、共有フォルダへのアクセスを提供します。また、リモートからコンピューターの電源を切ることができます。ダウンロードは無料です。  
  
www.advanced-ip-scanner.com  
```
    
### 012 放送大学を対象から外したいんですが。  
ラジコで配信は2023年度末で終了しています。  
  
### 011 アップデートに失敗したのですが。  
rescueを使用してください。  
rescueは本体がバグ等で起動しなくなった場合のエマージェンシープログラムです。本体に依存せずに変更を極力しないようにしています。  
  
### 010 radiko,radiruの録音で頭や後ろが切れます。  
PCの時間が正確になっていないようです。時間を設定しなおしてください。  
  
### 009 gdrive機能が使用不可です。  
現在、使用しているgdrive アプリではGoogleDrive の認証ができなくなっているようです。認証しようとすると「このアプリでは「Google でログイン」機能が一時的に無効」と表示されます。  
  
Application is not verified ・ Issue #514 ・ prasmussen/gdrive  
When visiting the url I get: Google sign-in for this application is temporarily disabled We have not yet verified this application for Google Login.  
  
### 008 同じ番組名のものをスキップできませんか。  
重複番組チェック機能を使ってみてください。ただし、注意事項があります。違う内容で同一番組名のものが存在することです。  
局指定の最後に以下のセクションを追加してください。ここに書かれたワードが番組名に存在するものはダブって録音されます。ほかにもあれば追加する必要があります。はっきりしているのは語学番組には有効だけど、ほかのCHでは有害な機能だということです。それ以外の用途の人はこの機能はOFFのままがいいと思います。あまり例外ワードが多くなるようだと、この機能は廃止するかもしれません。  
  
:exception_program  
#  
ニュース  
天気予報  
交通情報  
ラジオ体操  
気象情報  
株式市況  
名曲の小箱  
イマジネーター  
  
### 007 ディスクフルを回避できませんか？  
録音データ領域制御機能を使ってみてください。設定した量を超えると自動的に古いものから削除します。  
  
### 006 ディスク容量が足りなくなったことを知る方法はありませんか。  
メール送信機能を使ってみてください。設定容量以下になったらメールが届きます。  
  
### 005 timefree録音時にradikoの同一番組を削除できませんか。  
パラメータ設定で、timefree_radiko_del = 1にすると、タイムフリー録音完了時にradiko ディレクトリを調べて同一ファイルがあれば消します。  
  
### 004 NHK聞き逃しでアルバムアーティストが９９になるんですが。  
NHK聞き逃しの場合、アルバムアーティストTAGに局名（r1,r2,fm）を設定していますが、番組によってはこれが99になる場合があります。NHK側の問題ですので、rfriendsでは対処できません。  
  
### 003 VLCプレーヤで再生するとジャケット画像が出ません。  
ほかのプレーヤでは表示されるのにvlcだけ表示されるものと表示されないものがあります。その場合、  
、%APPDATA%\vlc\art\artistalbum （\ は半角の￥）の内容を削除すると表示されるようになります。  
vlcはジャケット画像を一旦ここに保存していて、それを表示しているようです。  
vlcの代わりにMPC-BEプレーヤの使用をお勧めします。  
  
### 002 現在いる場所と異なる地域になっているのですが。  
メニュープログラムを再起動するか、radikoの地域情報の確認/更新機能を使用してください。  
パソコンの場合、radikoはIPアドレスで地域を判定しています。radikoにアクセスすると地域判定がおこなわれます。rfriendsはradikoに負荷をかけないために毎回アクセスせずに一度得た地域情報を１時間保持し、次にアクセスしたときに前回より１時間以上経過していたら更新することにしています。ところが出張や旅行等で他県に移動した直後は、地域は変わったのに地域情報が変わらないということが発生してしまいます。そこで、この機能ですぐに地域情報を更新できるようにしています。ただし、これは地域情報を自由に変更できるという意味ではありません。今接続している状況に即時更新できるだけです。  
  
これでも変わらない場合、契約しているベンダーが提供するIPアドレスが異なる地域となっていることが考えられます。ネットの切断/再接続をすると大丈夫な場合があります。  
  
### 001 ラジコとタイムフリーのキーワードを同じにしたい。  
パラメータ編集で[timefree]定義のところで  
$timefree_keyword_type = 0;  
に設定してください。  
  
  
  
  
