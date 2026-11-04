<img src="https://github.com/teamhimeh/simutrans/blob/OTRP/documentation/logo/OTRP_logo.png" width="600">  

（ロゴ提供： [128な人](https://twitter.com/128na) ）  

English document is not available. Please use a translation service.

# OTRPとは？
本家simutrans standardに機能をいくらか付け加えた改造版Simutransです．  
- 道路で片側二車線走行．往復4車線高速道路が作れるようになります．
- 道路に市道化防止・自家用車進入禁止を設定
- 範囲整地・建築ツールなど大規模開発に適したツール群
- [運行スケジュールの高度な設定．発車時刻の絶対時間指定や，乗降禁止](https://github.com/teamhimeh/simutrans/wiki/%E3%82%B9%E3%82%B1%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB%E3%82%A6%E3%82%A3%E3%83%B3%E3%83%89%E3%82%A6%E3%81%AE%E8%AA%AC%E6%98%8E)，[ほかの路線のスケジュールで継続運行](https://github.com/teamhimeh/simutrans/wiki/%E3%82%B9%E3%82%B1%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB%E7%B5%82%E7%82%B9%E3%81%8B%E3%82%89%E5%88%A5%E8%B7%AF%E7%B7%9A%E3%81%AE%E3%82%B9%E3%82%B1%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB%E3%81%B8%E3%82%B8%E3%83%A3%E3%83%B3%E3%83%97%E3%81%99%E3%82%8B%E6%A9%9F%E8%83%BD)
- [列車の増解結](https://github.com/teamhimeh/simutrans/wiki/%E5%A2%97%E8%A7%A3%E7%B5%90%E6%A9%9F%E8%83%BD-Coupling)と[連結入出庫](https://github.com/teamhimeh/simutrans/wiki/%E9%80%A3%E7%B5%90%E5%85%A5%E5%87%BA%E5%BA%AB%E6%A9%9F%E8%83%BD-coupling-convoy-enter-and-leave-depot) (v59より船舶、v61より自動車も増解結できます)
- [斜めタイル停留所(v33_1以降)・勾配タイル停留所(v57_0_1以降)](https://github.com/teamhimeh/simutrans/wiki/%E6%96%9C%E3%82%81%E3%82%BF%E3%82%A4%E3%83%AB%E5%81%9C%E7%95%99%E6%89%80%E3%83%BB%E5%8B%BE%E9%85%8D%E3%82%BF%E3%82%A4%E3%83%AB%E5%81%9C%E7%95%99%E6%89%80%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
- [所要時間に基づいた旅客経路検索機能](https://github.com/teamhimeh/simutrans/wiki/%E6%89%80%E8%A6%81%E6%99%82%E9%96%93%E3%83%99%E3%83%BC%E3%82%B9%E6%97%85%E5%AE%A2%E7%B5%8C%E8%B7%AF%E6%8E%A2%E7%B4%A2%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
- [車両や編成の反転](https://github.com/teamhimeh/simutrans/wiki/%E7%B7%A8%E6%88%90%E5%8F%8D%E8%BB%A2%E6%A9%9F%E8%83%BD-%E9%80%A3%E7%B5%90%E8%A6%AA%E5%AD%90%E9%96%A2%E4%BF%82%E5%8F%8D%E8%BB%A2%E6%A9%9F%E8%83%BD-reverse-convoy---reverse-convoy-coupling) (反転時用画像は[こちら](https://github.com/teamhimeh/simutrans/wiki/%E7%B7%A8%E6%88%90%E5%8F%8D%E8%BB%A2%E6%99%82%E7%94%A8%E7%94%BB%E5%83%8F%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6-Image-for-Reversing))
- [非電化区間の電車の乗り入れ機能](https://github.com/teamhimeh/simutrans/wiki/%E9%9B%BB%E5%8C%96%E3%81%AE%E5%8F%96%E3%82%8A%E6%89%B1%E3%81%84%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6) ([非電化区間走行時のパンタ下げ機能](https://github.com/teamhimeh/simutrans/wiki/%E7%B7%A8%E6%88%90%E5%8F%8D%E8%BB%A2%E6%99%82%E7%94%A8%E7%94%BB%E5%83%8F%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6-Image-for-Reversing#%E9%9B%86%E9%9B%BB%E8%A3%85%E7%BD%AE%E4%B8%8D%E4%BD%BF%E7%94%A8%E7%94%BB%E5%83%8F%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6-image-for-no-electric))
- [車両の描画位置オフセット機能](https://github.com/teamhimeh/simutrans/wiki/way%E3%81%AB%E3%82%88%E3%82%8B%E8%BB%8A%E4%B8%A1%E3%82%AA%E3%83%95%E3%82%BB%E3%83%83%E3%83%88%E6%A9%9F%E8%83%BD-vehicle-offset)と[1マスでのすれ違い](https://github.com/teamhimeh/simutrans/wiki/way%E3%81%AB%E3%82%88%E3%82%8B%E8%BB%8A%E4%B8%A1%E3%82%AA%E3%83%95%E3%82%BB%E3%83%83%E3%83%88%E6%A9%9F%E8%83%BD-vehicle-offset#%E9%89%84%E9%81%93%E3%81%AB%E3%81%8A%E3%81%91%E3%82%8B%E3%81%99%E3%82%8C%E9%81%95%E3%81%84%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
- 路面電車(tram-track)車両/編成を鉄道車庫に表示
- [MCPサーバー機能](https://github.com/teamhimeh/simutrans/wiki/MCP-Server)
- [編成テンプレート機能](https://github.com/teamhimeh/simutrans/wiki/%5Bv55.3%E2%80%90%5D-%E7%B7%A8%E6%88%90%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88%E6%A9%9F%E8%83%BD%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
- [徒歩乗り換え機能](https://github.com/teamhimeh/simutrans/wiki/%E6%89%80%E8%A6%81%E6%99%82%E9%96%93%E3%83%99%E3%83%BC%E3%82%B9%E6%97%85%E5%AE%A2%E7%B5%8C%E8%B7%AF%E6%8E%A2%E7%B4%A2%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6#%E5%BE%92%E6%AD%A9%E9%80%A3%E7%B5%A1)
- [航送機能](https://github.com/teamhimeh/simutrans/wiki/航送機能)

といった機能が使えるようになります．
- 導入は簡単です．コンパイルなどは必要ありません．
- セーブデータはいつでもsimutrans standardの形式に戻せます．
- simutrans standardと全く同じように使えます．OTRPの機能を一つ一つ探検してみてください．

本家フォーラム: https://forum.simutrans.com/index.php?topic=16659.0  
Twitterハッシュタグ： [#OTRPatch](https://twitter.com/hashtag/OTRPatch?src=hash)

# ダウンロード
### 本体
- [**本体ダウンロードはこちら**](https://github.com/teamhimeh/simutrans/releases) 
- [日本語化ファイル`ja.OTRP.tab` はこちら](https://raw.githubusercontent.com/teamhimeh/simutrans/OTRP-KUTAv6/documentation/ja.OTRP.tab) (お使いのpakフォルダの`pak_hogehoge/text/`に入れてください)
### 追加ファイル
本体の他に、以下をpakセットフォルダの中に配置してください。

- [ribi-arrow.pak](https://ftp.iij.ad.jp/pub/osdn.jp/otrp/76098/RibiArrow.zip)
- [good.Reverse.pak](https://github.com/teamhimeh/simutrans/releases/download/v44_5/good.Reverse.pak)
- [good.Reverse_No_Electric.pak](https://github.com/teamhimeh/simutrans/releases/download/v52/good.Reverse_No_Electric.pak)
- [good.No_Electric.pak](https://github.com/teamhimeh/simutrans/releases/download/v52/good.No_Electric.pak)
- [航送用pak](https://github.com/teamhimeh/simutrans/wiki/%E8%88%AA%E9%80%81%E6%A9%9F%E8%83%BD#%E7%A9%8D%E8%BC%89%E9%87%8F%E3%81%AE%E8%A8%AD%E5%AE%9A%E6%96%B9%E6%B3%95)

v35_1以降の過去のバイナリは https://github.com/teamhimeh/simutrans/releases から取得できます。

<details>
<summary>v35以前のバイナリについて</summary>
<p>OSDNは、2023年7月ごろより機能を停止しています。このため、現在はミラーサイトをダウンロードリンクとして案内しています。</p>
<p><a href="https://ftp.iij.ad.jp/pub/osdn.jp/otrp/">ミラーサイト（IIJ）</a></p>
<p><a href="https://osdn.net/projects/otrp/">もともとのOSDNのプロジェクトページ</a></p>
<p><a href="https://github.com/teamhimeh/simutrans/wiki/OTRP-Releases">v35以前のリリースノート</a></p>
</details>

# 導入方法
1. ribi-arrow.pak と good.Reverse.pakをDLしてお使いのpakセットに入れる
2. pakフォルダの中にあるmenuconfでsimpletoolsの37番に適当なキーを割り当てる．例えばmenuconf.tabに`simple_tool[37]=,:`と追記すればコロンを押すとRibiArrowが出現する．
3. 本体(122.0を推奨)をDLし，simutrans.exeが入ってる所と同じディレクトリに、OTRPの実行ファイルを入れる．
4. OTRPの実行ファイルを起動する．

以上で導入完了です。ゲームを保存する際は, standard版のsveファイルを上書きしないように気をつけましょう．

## 本体のバージョンについて
OTRPは、最新版ではなく、バージョン122.0の本体に導入する必要があります。
[https://sourceforge.net/projects/simutrans/files/simutrans/122-0/](https://sourceforge.net/projects/simutrans/files/simutrans/122-0/) から、自分のOSに合うものを取得してください。
また、Paksetは122.0に対応したものを導入してください。最新版のPaksetでは、正常に動作しないことがあります。  
[追記1] v51では、124.3.1のpaksetおよびセーブデータのロードに対応しいています。ただし、一部122.0から124.3.1までに導入された機能が使用できません。
[追記2] v51_1_1以降では、windows版等においてOSのシステムフォントを読み込めるようになり、fontファイルを追加で入れなくても動作するようになりました。
[追記3] v52_1以降では、124.3.1のインストーラーによってインストールされたpaksetをフォルダの移動なしにロード可能です。

## macユーザーの皆さまへ

- 本体のzipファイルを解凍してappファイルが生成されたら、コマンド `xattr -dr com.apple.quarantine <appファイル名>.app` を実行してからappを実行してください。
  - 例: `xattr -dr com.apple.quarantine sim-mac-OTRPv55_10.app`
  - 配布されているバイナリはAppleによる認証を受けていないため、上のコマンドにて`com.apple.quarantine` 属性を外す操作を行なっています。"システム環境設定"上での実行許可では正常に起動できません。

## linuxユーザーの皆さまへ
OTRPの動作にはzstdというライブラリのインストールが必要です．  
[zstd](https://github.com/facebook/zstd)をソースからコンパイルの上，`make install`してください．バージョン1.4.4以上が必要です．

## ja.tabについて
https://github.com/teamhimeh/simutrans/blob/OTRP-KUTAv6/documentation/ja.OTRP.tab にOTRP用ja.tabを置いておきました．ご自由にお使いください．

# 使い方
OTRPは使い方を知らなくてもstandardと同じように遊べるようになっています．少しずつ理解していきましょう．
## 道路の設定
![fig1](https://github.com/teamhimeh/simutrans/raw/OTRP/documentation/images/fig1.png)  
道路アイコンを**Ctrlキーを押しながら**選択すると追い越しモード等を設定できます．
設定は道路アイコン上にも反映されます．

[追越モード]
- [O] 片側二車線一方通行 (oneway): 道路を一方通行にして二車線同じ方向で通行するモードです．このモードの時は道路が一方通行になるので建設時は「:（コロン）」を押して接続方向を確認してください．停留所では左側車線に停車します．
- [H] 追越車線にも停車 (halt mode): 片側二車線一方通行の派生形で，停留所において追越車線でも客扱い・荷捌きをします．走行中の挙動は片側二車線一方通行と同じです．
- [T] 対面通行 (twoway)**(デフォルト)**: 本家standardの道路と同じ挙動をする、片側一車線のモードです．対向車が来ないことが保証されるときのみ追い越しできます．
- [L] 停車中の車のみ追越 (only loading convoy): 停車中の車のみ追い越しをする、片側一車線のモードです．
- [P] 追越禁止 (prohibited): 一切の追い越しが禁止される、片側一車線のモードです．
- [I] 車線反転 (inverted): 対面通行モードの状態から車線が左右反転します．
- [E] 一編成専用区間(exclusive area): 連続する区間に最大1本しか進入できません.
- [S] 追い越し車線は停車のみ可(passing lane stop only): 追い越し車線は停車のみできます.
-----
[その他]
- 市道化を禁止する(avoid becoming cityroad):（地面の道路にのみ有効）有効化すると道路は市道化しなくなり、市道が分岐することもなくなります．
- 自家用車進入禁止(citycars do not enter): 自家用車の進入を禁止します．
- 建物を接道しない(no building adjacent):（市道化を禁止する場合にのみ有効）道路に沿って建物が広がるのを防ぐことができます．
- 市道の分岐を許可(can branch cityroad):（市道化を禁止する場合にのみ有効）市道が分岐することのみを許可します．
- 歩行者通行禁止(pedestrians do not enter): 歩行者の進入を禁止します(自動車専用道や道路を路盤として使用する景観アドオン用/自動車の流動には影響しません)．
-----
[高度のオフセット] （高架橋のみ）
- 高度のオフセット: 高架橋の高度を調整できます．スロープツール等の高さと同じです．v50.2から、高さ-1（通常の半分の高さの高架橋）を建設できます．

### 道路確認ツール
「:（コロン）」キーを押すと，道路の接続方向が矢印で確認できます．（表示設定ウィンドウにあるボタンからも使用できます．）また，市道化防止や自家用車進入禁止が設定されている場合以下に従って色が変化します．
- 市道化防止が有効 → 緑
- 自家用車進入禁止が有効 → ピンク
- 市道化防止・自家用車進入禁止がともに有効 → オレンジ

v47以降では、新規道路敷設時に道路の接続予定方向の矢印が表示されるようになりました。

### 追い越しに関する個別設定
スケジュールから走行車線を指定することができます。スケジュールの各駅から、「追い越さない」ボタンを押すと、その駅に向かっている間は追い越しを行いません。（ただし、上記invertedモード時、下記右折の車線誘導時には追い越し車線に進入します。）

## 車線誘導標識
交通量が増えてくるとこのように分岐部分で渋滞が発生することがあります．  
![fig3](https://github.com/teamhimeh/simutrans/raw/OTRP/documentation/images/fig3.png)  
これは内側車線の車が車線をまたいで出口に進もうとして外側車線を塞いでしまうためです．一般道の複数車線信号つき交差点ではこの傾向がより顕著になります．  
OTRPでは標識を使うことで車がどちらの車線を使うか誘導することができます．oneway属性の道路上に一方通行標識を設置すると車線誘導標識になります．車線誘導は「intersection」で示されている座標（標識が設置されたところから次の交差点）まで有効です．  
![fig4](https://github.com/teamhimeh/simutrans/raw/OTRP/documentation/images/fig4.png)  
「Left」を有効にすると次の交差点で左に進む車のみ左車線に誘導します．「Right」は右に進む車のみ右車線に誘導します．次の交差点がT字路のばあい，例えば左方向のみに分岐しているT字路であれば直進は右に進むという扱いになります．（なのでRightを有効にすると直進車が右車線に誘導されます．）  
車はこの標識を通過すると指示された車線に移ろうと**努力はします**が交通量が多すぎると車線移動に失敗することがあります．  
なおcitycarでは標識と交差点の距離がcitycar_max_look_forward未満の場合のみ有効です．（設定項目の章を参照）

## 車両描画位置の変更
pak128では鉄道車両の描画位置変更が行われた影響で，古い車両アドオンが新描画位置軌道から浮く現象が発生しています．  

![fig10](https://github.com/teamhimeh/simutrans/raw/OTRP/documentation/images/fig10.png)  
713氏作　[Emu]JRK Limited Express Electric Cars "Intercity Kyushu" Set/ＪＲ九州　特急列車「インターシティ九州」セット　より

車庫画面で下図赤枠のボタンを押し，「set offset」と表示されるようにしてから車両を選択すると，その車種は4px下に描画されるようになります．これで，新描画位置軌道上に走らせても車両の位置が正しくなります．  
![fig11](https://github.com/teamhimeh/simutrans/raw/OTRP/documentation/images/fig11.png)  

オフセットの設定は，pakxyz/config/reposition.tabに保存されます．reposition.tabはテキストファイルなので手で編集することもできます．  
なお，車庫画面でset offsetが出てくるのと，reposition.tabが保存されるのは128系のpakサイズでsimutransを起動したときのみです．reposition.tabの読み込みはその他のサイズのpakで起動したときも行われます．

また、v51よりsimuconf.tab内にオフセット値を設定することで、すべての車両を一括で移動させることができるようになりました。
これにより、描画上の過走などを防止できます。

## スケジュール設定
OTRPでは高度なスケジュール設定により，より柔軟な運行ができるようになっています．  
スケジュール画面で「詳細設定を展開」の三角形アイコンをクリックすると，詳細設定が出現します．詳細設定を閉じるには，もう一度三角形アイコンをクリックします．  
![fig12](https://github.com/teamhimeh/simutrans/raw/OTRP/documentation/images/fig12.png)  

スケジュールウィンドウの表示内容一覧は[こちら](https://github.com/teamhimeh/simutrans/wiki/%E3%82%B9%E3%82%B1%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB%E3%82%A6%E3%82%A3%E3%83%B3%E3%83%89%E3%82%A6%E3%81%AE%E8%AA%AC%E6%98%8E)

### スケジュール全体に対する設定
- **臨時系統**：このスケジュールは経路検索に影響を与えなくなります．一時的な混雑解消用の直通路線の設定によって旅客の経由地を変更させたくない場合に便利です．
- **応荷重制御**：このスケジュールが登録された編成は，積載率に関わらず満載時の加速度で運転します．
- **最高速度**：このスケジュールにおける最高速度を指定できます．0は指定なしです．

### 停車エントリに対する設定
- **乗車不可(No Load)**：この停留所で乗車・積載が不可能になります．すなはち，降車専用になります．
- **降車不可(No Unload)**：この停留所で降車・荷降ろしが不可能になります．すなはち，乗車専用になります．
- **全員降車(Unload All)**：この停留所ですべての積載物を一度降ろします．すなはち，乗り換え扱いになります．
- **臨時乗車不可(Temporary Load)**：この停留所から乗車する客は発生しません．ただし、他路線により既に発生している客は乗車できます．
- **臨時降車不可(Temporary Unload)**：この停留所で下車する客は発生しません．ただし、他路線により既に発生している客は降車できます．
- **臨時全員降車(Temporary Unload All)**：この停留所を跨ぐ客は発生しません．だたし、他路線により既に発生している客は通しで乗車できます．
- **出発直前に積載(Load before departure)**：発車時刻まで待機している間は積載しません．
- **編成を反転する**：この停留所で編成の向きを反転します．
- **連結を反転する**：編成が親編成である（子編成を持つ）とき，この停留所で連結の親子関係を反転します．
- **最大乗車率**：その駅で乗車可能な最大乗車率を設定します．各車両の乗車率の最大値が入力した値になります．ただし，既に乗車率が超過している場合は，超過している人はそのまま乗車継続します．**積むまで待機**と併用する場合は，積むまで待機の乗車率はここで入力した値以下にする必要があります．
- **編成最高速度を上書きする**：この駅からの最高速度です．設定値は次にスケジュールの停車エントリまたは編成ウィンドウで上書きされるまで維持されます．
- **加速度を上書きする**：この駅から加速度の上限を設定します．設定値は次にスケジュールの停車エントリはたは編成ウィンドウで上書きされるまで維持されます．

乗車不可・降車不可を両方有効にすると，乗車・降車ともにできなくなりますので，運転停車となります．

### 増解結
本機能はInternational Forumで議論中の機能の先行実装です． [本家フォーラムのスレッドはこちら](https://forum.simutrans.com/index.php/topic,19064.0.html)

増解結の使い方は [こちらを参照](https://github.com/teamhimeh/simutrans/wiki/%E5%A2%97%E8%A7%A3%E7%B5%90%E6%A9%9F%E8%83%BD-Coupling)してください。また、一部の図解は[初期のドキュメント](https://github.com/teamhimeh/simutrans/blob/OTRP-KUTAv6/documentation/how_to_convoy_coupling.pdf) も参照できます．

### 発車時刻指定
「発車時刻まで待機」を有効にすると，予めスケジュールされた時間に発車するようになります．発車時刻には，ゲーム画面左下部に表示されている時間軸が使用されます．  
![fig13](https://github.com/teamhimeh/simutrans/raw/OTRP/documentation/images/fig13.png)  
この場合，一ヶ月が1440等分され，発車時間として使用されます．ゲーム内時間を使用しないのは，ゲーム内の月日表示は月によって一日の長さが異なるためです．一ヶ月を何等分するかは，高度な設定の「全般」タブにある **spacing_shift_divisor** で設定できます．デフォルトは1440です．

発車時間を指定するには，月あたりの **発車本数**，**オフセット**，**遅延許容時間** を設定します．月あたりの発車本数を**F**，オフセットを**D**とすると，1ヶ月を1440等分した時間軸で，(1440/**F**)×**n**+**D** (0≦**n**<**F**) の時間に発車します．例えば，月当たり発車本数を8，オフセットを20に設定すると，発車の間隔は1440/8=180となり，20, 200, 380, 560,...の時間に発車するようになります．

遅延許容時間を設定すると，正規の発車時刻から許容時間以内は発車が許可されます．例えば，遅延許容時間が30，正規の発車時刻の一つが100の場合は，列車が100+30=130までに発車できるのであればそのスロットでの発車が許可されます．

「全て同じ発車時刻設定を適用」を有効にすると，それを有効にして以降の発車本数，オフセット，遅延許容の設定がそのスケジュールの全エントリに適用されます．

#### 路線間での発車枠の共有
路線に設定されたスケジュールの場合は、発車スロットを他路線と共有することができます。スケジュール設定画面において、発車スロットを共有したい路線を下図のように選択してください。

<img width="307" alt="image" src="https://github.com/teamhimeh/simutrans/assets/23522523/6150c799-ab55-4cdf-b485-3525fc74eaff">

路線Aに所属する停車エントリαと路線Bに所属する停車エントリβ間で発車枠が共有される条件は以下の通りです。
- 路線Aの設定画面において、路線Bが発車スロット共有路線として指定されている。（路線B側で路線Aを共有路線として指定してもokです。）
- 停車エントリαおよびβは、「スケジュール内で何番目か」および「停車する駅」が同一である。

発車スロット共有路線として選択ボックスに表示される路線は、以下のように決まります。
- 他のどの路線とも発車枠を共有していない場合　... スケジュールが所属する路線が表示されます。
- 1つ以上の他路線と発車枠を共有している場合 ... 発車枠を共有する他路線のうち、いずれか一つが表示されます。

他路線との発車枠共有を解除したい場合は、路線選択ボックスの中で `<新しい発車枠グループ>` を選択してください。

### 徒歩乗り換え機能
Experimental/Extendedにも存在する徒歩乗り換え機能ですが、OTRPでもv58より有効化されています。ただし、**徒歩乗り換え可能な貨物は「旅客`Passagiere`」のみです**。

- 「高度な設定」の「経路」タブから、「徒歩乗り換えを有効化」を選ぶと使用可能です。
- 徒歩乗り換えに関する経路検索上のペナルティ(選ばれにくさ)を「高度な設定」で設定可能です。ルートコスト法と所要時間ベースの両方で設定できます。単位はそれぞれ「徒歩乗り換え1マスあたりのタイムロス」となります（同じ乗り換え回数でも徒歩乗り換えの距離が遠いほどペナルティが大きくなります）。
- 同時に、出発/到着地点から最寄り駅までの距離が遠い場合にペナルティを「高度な設定」から設定可能です。有効な場合、徒歩乗り換えのペナルティと同等のペナルティが課されるため、最寄り駅を積極的に使うようになります。
- 徒歩乗り換えは、2つの駅の集客範囲が互いに被っている場合に有効ですが、旅客は複数回連続して徒歩乗り換えをしません(Extendedとは異なります!)。また、最初に駅に到着した客、および駅から目的地まで歩く下車客は徒歩乗り換えをしません(別の駅への徒歩乗り換えによって疑似的に有効範囲が広がることはありません)。

## ツールの追加

OTRPでは、いくつかのツールを追加しています。[ツールの一覧はこちら](https://github.com/teamhimeh/simutrans/wiki/%E3%83%84%E3%83%BC%E3%83%AB%E5%AE%9A%E7%BE%A9)。ツールの追加方法は、[日本語化wiki](https://japanese.simutrans.com/index.php?%C0%DF%C4%EA%A5%D5%A5%A1%A5%A4%A5%EB/menuconf.tab)を参考にしてください。

【注意】ツールの番号がStandard(v124以降)と競合しています。Standard(v124以降)のmenuconf.tabやツールバーをOTRPでそのまま使用すると、他のツールが呼び出されるなどの予期せぬ不具合が生じる可能性があります。



## Squirrel API

### IOライブラリ

OTRP v29_5より，Squirrel Standard Libraryのうち，[I/Oライブラリ](http://www.squirrel-lang.org/squirreldoc/stdlib/stdiolib.html) が追加で利用できるようになっています．また，マルチバイト文字を扱うために`file` クラスに以下の関数が追加されています．

- `file.readstr(n)` ... 最大n（`integer` ）バイトの文字列をファイルから読み，`String` で返します．
- `file.writestr(str)` ... ファイルに`String` 型文字列 `str` を書き込みます．

例）

```squirrel
local myfile = file("myfile.txt","r")
local txt = myfile.readstr(100)
print(txt)
myfile.close()
  
myfile = file("out.txt","w")
myfile.writestr("Simutransへようこそ")
myfile.close()  
```

### guiクラス

OTRP v29_6より、[guiクラス](http://dwachs.github.io/simutrans-sqapi-doc/classgui.html) に以下の関数が追加されています。

- static void **jump** (coord pos) ... 指定された座標に画面をジャンプします。
- static void **close_all_windows** () ... 画面中のすべてのウィンドウを閉じます。
- static void **take_screenshot** () ... スクリーンショットを撮ります。
- static void **set_zoom** (int val) ... 画面の拡大率を指定します。拡大率（`val`）は0（最小）〜9（最大）の10段階です。

### haltクラス
OTRP v51より、[haltクラスのget_connections()スメソッド](http://dwachs.github.io/simutrans-sqapi-doc/classhalt__x.html#a3566a3403a34e51a7aa58b76bc5c7198)に戻り値の型を変わりました

- 以前：
array<halt_x> halt_x::get_connections(good_desc_x freight)
- これから：
connection = {halt_x, integer, line_x/convoy_x}
array<connection> halt_x::get_connections(good_desc_x freight)

`conn.halt -> halt_x` 接続されたhalt
`conn.weight -> integer` この接続の重み(所要時間とか)
`conn.line -> line_x/convoy_x` この接続を使う路線

例）
```
local stations = file("routing_stations.csv", "w")
local halt
local all_goods = good_desc_list_x();
local haltstr
local position
local connections
local target
local weight
local line

foreach (halt in halt_list_x()) {
	if (halt) {
		if (halt.get_line_list().get_count() >= 1) {
			haltstr = halt.get_name()
			position = tile_x(0, 0, 0) + halt.get_tile_list()[0]

			stations.writestr(haltstr + "\t" + position + "\t")

			connections = halt.get_connections(all_goods[0])

			for (local index = 0; index < connections.len(); index++) {
				stations.writestr("")
				target = connections[index].halt
				weight = connections[index].weight
				line   = connections[index].line
				stations.writestr("{'connection': '" + target.get_name() + "', 'weight': " + weight + ", 'line': '" + line.get_name() + "'}" + ";")
			}

			stations.writestr("\n")
		}
	}
}
stations.close()
```

### scheduleクラス
OTRP v51より、[schedule_xクラス](http://dwachs.github.io/simutrans-sqapi-doc/classschedule__x.html)に`base_waiting_time`変数を追加された

### schedule_entryクラス
OTRP v51より、[schedule_entry_xクラス](http://dwachs.github.io/simutrans-sqapi-doc/classschedule__entry__x.html)にx,y,zの座標をちゃんと読み込み出来るように修正しました
```
local lines = file("routing_lines.csv", "w")
local entries
local line
local player_lines
local stop


for (local index = 0; index < player_counts; index++) {
	player_lines = player_x(index).get_line_list()
	if (player_lines) {
		foreach (line in player_lines) {
			if (line.get_goods_catg_index().len() > 0 && line.get_goods_catg_index()[0] == 0) {
				lines.writestr(line.get_name() + "\t")
				entries = line.get_schedule().entries
				lines.writestr(line.get_schedule().base_waiting_time + "\t")
				foreach (entry in entries) {
					stop = tile_x(entry.x, entry.y, entry.z).get_halt()
					if (stop) {
						lines.writestr(stop.get_name() + ";")
					}
				}
				lines.writestr("\t" + line.get_waytype())
				lines.writestr("\n")
			}
		}
	}
}

lines.close()
```

## スクリプトジェネレーター

マップ内の線路や駅舎などを建設スクリプト化する機能です．スロープ（坂），way，wayobj，標識・信号，駅舎がSquirrel script化されます．  
出力されるスクリプトの動作には[ひめしツールキット](https://www.japanese.simutrans.com/index.php?%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8%B3%AB%C8%AF#q6664af6)が必要です．ダウンロードした上で，ライブラリファイルを同梱してお使いください．

### 使い方

1. general_tool[44]を呼び出します．（menuconf.tabでキーを割り当ててください．例：`general_tool[44]=,,,|` で「|」キーが割り当てられます． ）
1. スクリプト化する範囲をドラッグで選択してください．ドラッグの起点が基準点になります．
1. 保存ダイアログが出現するので，ファイル名を入力し保存してください．拡張子「.nut」は自動で付加されます．
1. ファイルは`simutrans/generated-scripts/`に出力されます．適当なdescription.tabを書いた上で，hm_toolkit_v1.nutと合わせてご利用ください．

## その他
- 現在更新を停止しているKU-TA版(金沢大学・金沢工業大学鉄道愛好会による改造版Simutrans)に実装されていた各機能を取り込んでいます。具体的な内容は、[金沢大学・金沢工業大学鉄道愛好会さまによる解説ページ](https://kanazawaxpress.blog.fc2.com/blog-entry-222.html)を参照してください。
- 運賃収受に伴う金額表示をON/OFFできるようになりました．表示設定ウィンドウから切り替えられるほか，simple_tool[38]にキーを割り当てることでも切り替えることができます．
- 交差点でのスムーズな通行を実現するため，交差点タイルでは車両がタイルを予約しています．予約状況は鉄道の閉塞予約解除ツール（bキー）を使うことで確認できます．タイルをクリックすることで予約を手動で解除することもできます．
- 駅/停留所の公共化ツールをshiftを押しながら使うと，現在有効なプレイヤー所属の停留所になります．ctrlキーを押しながら使うと，駅設備をもとのプレイヤー所有にしたまま公共化（公共駅だが建物を建設したプレイヤーが建物を撤去できる）できます．
- 建築物建設ツールで範囲選択ができるようになりました．選択された範囲に現在有効な建築物を配置します．（[shingoushori][1]氏による実装）なお，市内建築物に限り複数種類を選択することが可能です．
- 撤去ツールでも範囲選択が可能です．shiftキーを押すと選択された範囲の全オブジェクトを削除（立体的な選択も可能），shift+ctrlキーで選択された範囲から上の高度に対しても全オブジェクトを削除します．（[shingoushori][1]氏による実装）
- ctrlキーを押しながら土地上げ下げツールを使うと，選択された範囲が始点と同じ高度になります．（[shingoushori][1]氏による実装）
- ctrlキーを押しながらwayobj（架線）建設ツールを使うと，wayobjの設置間隔を設定できます．景観架線で架線柱を2マスごとに置く時などに便利です．
- ctrlキーを押しながら高架建設ツールを使うと，高架の高度オフセットを指定できます．1高度だけ地面から浮いた高架や，高高度の高架を建設するときに便利です．
- 起動時に出現するアドオン名重複警告はOTRPでは無効化されています．ただし，**-showoverlay** オプションをつけて起動したときはアドオン名重複警告が表示されます．
- longblocksignal（多閉塞信号）は検査した範囲をすべて予約するようになっています．すなはち，停車駅をこえて次の信号まで予約するようになっています．これは本家フォーラムで議論中の機能の先行実装です．
- 起動時に`-snapshot x,y,z,f`オプションで起動すると，スナップショットを撮影して終了します．x,y,zは中心座標，fはズーム率（0から9まで）です．異なるセーブファイルである固定地点のスクリーンショットを撮りたいときなどに便利です．
- 車庫画面で「置換編成に登録」を押すと，車庫に到着した編成の組成をその編成と同じにします．
- 路線ごとに駅間所要時間を表示できます．路線一覧ウィンドウから利用できます．時刻の単位は発車時間指定に使われているものです．
- 駅一覧ウィンドウのオプションで，「公共駅を含める」を有効にすると，自社の乗り入れがある公共駅も駅一覧ウィンドウに表示されます．
- 駅併合ツールは「設定」→「ライバル会社」画面にあります。ツールは公共事業プレイヤーで実行してください。
- 駅に滞留している貨物を一括で削除するツールを追加します。`general_tool[49]`にキーを割り当てることで使用できます。自社駅に使用でき、公共事業に限って全社の駅に使用できます。
- 専用アドオンを導入すると、斜めのタイルに停留所/駅を設置できるようになります。詳細は[斜めタイル停留所・勾配タイル停留所について](https://github.com/teamhimeh/simutrans/wiki/%E6%96%9C%E3%82%81%E3%82%BF%E3%82%A4%E3%83%AB%E5%81%9C%E7%95%99%E6%89%80%E3%83%BB%E5%8B%BE%E9%85%8D%E3%82%BF%E3%82%A4%E3%83%AB%E5%81%9C%E7%95%99%E6%89%80%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)を参照してください。
- 旅客や貨物の経路探索において、ルートコスト法のかわりに所要時間実績による探索を利用できます。有効化の仕方や詳しい説明は、[所要時間ベース旅客経路探索について](https://github.com/teamhimeh/simutrans/wiki/%E6%89%80%E8%A6%81%E6%99%82%E9%96%93%E3%83%99%E3%83%BC%E3%82%B9%E6%97%85%E5%AE%A2%E7%B5%8C%E8%B7%AF%E6%8E%A2%E7%B4%A2%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)を参照してください。
- (v48より)引退した産業が一定確率で閉業するモードを追加しました。設定よりONにすることができます。また、閉業してほしくない産業については各産業ウィンドウから「閉業しない」ように設定できます。
- (v49より)各産業ごとに、生産する貨物の出荷単位を設定可能になりました(デフォルト：10個)。
- (v50より)各駅の旅客・郵便・貨物属性をそれぞれオフにできるようになりました。
- (v50.2より)都市情報ウィンドウにて、都市の密度を確認できるようになります。
- (v50.2より)都市一覧ウィンドウにおける都市の並び替えについて，市街地の大きさ（建物のブロック数）による並び替えを追加します。
- (v51より)路線の色を設定可能です。
- (v51より)地図の路線網表示について、路線の所有社の色、および路線の色による表示が可能です。
- (v51より)旅客ルート検索ウィンドウについて、貨物についても検索可能になりました
- (v53より)車庫転送時、転送先を車庫一覧から選ぶことができます。ctrlキーを押しながら「車庫へ」もしくは「車庫に転送」ボタンを押してください。
- (v53より)車庫にある編成を別の車庫に転送できるようになりました。スケジュールに転送先の車庫1つのみを設定すると編成のスタートボタンが「車庫に転送」ボタンに変化します。
- (v53より)路線、編成のグラフについて、輸送量の個数×タイル数(いわゆるトンキロなどの量に相当)を表示できるようになりました(v53以前のデータ分は記録されていないため、古いデータを読み込んだ場合にはv53以前の分は0となります)。
- (v54より)貨物を生産する発電所が利用可能です。産業名(原名)の末尾に`kraftwerk`または`Power Plant`と付けることで使用できます。生産産業および中間産業が利用できます。
- (v54より)連結の不完全な編成(連結設定を守らない連結順序の編成)が出庫出来ます。※連結が不完全な編成は車庫ウィンドウで`allow invalid convoy`ボタンを押すと組成可能です。なお、連結の不完全な編成は単独走行および営業運転ができず、出力0の回送編成となります(そのため、自動車、船、飛行機での組成はできません)。
- (v54より)wav形式の音楽ファイルをBGMとして利用できます
- (v54より)ある産業に対して、接続可能な全産業に一度に接続できるようになります。産業網接続ツールについて`shift`キーを押しながら当該産業を2度クリックしてください。(`ctrl`キーを押しながら接続済み産業同士をクリックすると当該産業間の産業網接続が解除されます)
- (v58より)橋梁上に高架橋が建設可能です。
- (v63_1より)マップの高度ファイルを出力可能です。

# 設定項目
主にsimuconf.tabや「高度な設定」で編集する項目です．  
ほとんどのパラメータはゲーム内に保存されます．
## citycarについて
（この章で説明するパラメータは全て高度な設定の「経路」タブにあります．）
- citycarは交差点ごとにランダムに進行方向を決めて進みます．**citycar_max_look_forward** はcitycarが何マス先まで予め経路を決めておくかを定義します．citycarが車線固定標識に従うには経路情報が必要なため，車線固定標識と対象交差点の距離がこのパラメータ以上だとcitycarは車線固定ができません．但しこの値を大きくすると交差点におけるルート選択のタイミングが早まるため交通状況がルート選択に反映されるタイミングが遅くなります．
- citycarはルート決定をする時交差点に遭遇すると，各方向に対して重み付けをして確率的に方向を決定します．この際，**citycar_route_weight_crowded**, **citycar_route_weight_vacant**, **citycar_route_weight_speed** のパラメータ（以下それぞれcr, va, spと表記）を使用します．
    - 単一タイル上でUターンをするのは他に選択肢がない時のみです．
    - Uターンをする（鋭角に曲がる）方向 → 重みは**1**になります．
    - 道路上に停車している車があるとき，重みは**cr**になります．デフォルト値はcr=20です．
    - 道路が空いているときの重みは**va + speed × sp** となります．speedは道路の制限速度です．デフォルト値はva=100, sp=0です．  
    例) cr=20, va=100, sp=1, 道路の制限速度が60km/hのとき，その道路上に車が存在していなければ選択の重みはva + speed × sp = 100 + 60 × 1 = 160 となります．
- citycarは渋滞などにより交差点手前で停車している時，一定間隔（1倍速で約2秒おき）でルートの再検索を行います．適切に設定されたパラメータのもとでは，これによりデッドロックを予防することができます．

## 過積載について
(v50以降)設定から過積載を有効にすると、各スケジュールで最大乗車率を100%以上に設定可能になり、過積載ができます(旅客のみ、自動車と飛行機は対象外)。
- **allow overloading** (ルートタブにあります)のチェックを入れると、過積載が可能になります。
- **overloading revenue reduced** (ルートタブにあります)のチェックを入れると、過積載時の収入が減少(1車両あたりの収入総額が100%乗車時の総額まで減少)します。
- **overloading runningcost increase** (ルートタブにあります)のチェックを入れると、過積載時の走行費`running cost`が乗車率[%]/100[%]倍に増加します

## その他
- **advance_to_end**（ルートタブにあります）のチェックを外すことで列車のホームでの停車位置が実際に指定した位置になります．（デフォルトではstandardと同じく指定位置にかかわらず列車は先頭まで進みます．）なお指定した位置で編成がおさまらないときは編成全体がおさまるまで前進します．（extendedと同じです．）
- **routecost_halt**, **routecost_wait** （ルートタブにあります）を変更することで，旅客の乗り換え駅を制御することができます．routecost_haltは1駅ごとのルートコスト，routecost_waitは1回乗り換えするごとのルートコストです．デフォルト値はそれぞれ1と8です．
- **first_come_first_serve**（ルートタブにあります）のチェックを入れることで，駅，停留所に先に来た乗客から車両に乗るようになります．デフォルトでは無効です．
- (v50以降)**reverse_by_default** (ルートタブにあります)のチェックを入れると、駅・中継点の折り返し発車時、およびスケジュール変更等における折り返し運転時に車両・連結順序を自動的に反転するようになります。(simuconf.tabでも設定可能)
- (v51以降)飛行機の飛ぶ高さを設定可能です(standard準拠の高さ3と、KUTA準拠の速度依存の高高度飛行)。
- (v51以降)人口増加の基準となる人口値を設定可能です。従来の1000人,10000人の基準を変更することにより、各マップに適した発展度合いを柔軟に設定可能になります。
- (v51以降)ホーム長が不足する駅でも下車を許可できます。高度な設定で編集後、実際に許可する駅ごとに設定が必要です。
- (v51以降)勾配の摩擦係数を、112.3以前の旧坂基準の値と120.0以降の緩急坂の値で切り替えが可能になります。
- (v51以降)`bits_per_month`の最大値を28に引き上げました

# データの互換性
## アドオンの互換性
Simutrans standard 122.0で読み込めるアドオンであれば全て使えます．123.0以降用のアドオンもほとんど使えますが、非対応の機能があるかもしれません。

なお、以下のアドオンはOTRP専用です。

- ribi-arrow
- [斜めタイル停留所アドオン・勾配タイル停留所アドオン](https://github.com/teamhimeh/simutrans/wiki/%E6%96%9C%E3%82%81%E3%82%BF%E3%82%A4%E3%83%AB%E5%81%9C%E7%95%99%E6%89%80%E3%83%BB%E5%8B%BE%E9%85%8D%E3%82%BF%E3%82%A4%E3%83%AB%E5%81%9C%E7%95%99%E6%89%80%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
  - 斜めタイル停留所アドオン、および勾配タイル停留所アドオンは、standard版やv44_5以前のOTRPではエラーとなります。ご注意ください。
- [編成反転対応車両アドオン](https://github.com/teamhimeh/simutrans/wiki/%E7%B7%A8%E6%88%90%E5%8F%8D%E8%BB%A2%E6%99%82%E7%94%A8%E7%94%BB%E5%83%8F%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6-Image-for-Reversing)
  - standard版やv44_5以前のOTRPでもロードできますので、アドオンを配布する際はstandard版と分けて配布する必要はありません。ただし、standard版では編成反転機能は利用できません。  
v54以降はstandard用最新pak(makeobj 60.9使用)およびextended用のpakもロード可能です（extended用の機能は使用できません）  

## セーブデータの互換性
- simutrans standardのデータは120.3を含めそのまま読み込めます．
- extended版OTRPとの互換性はありません．
- 一度セーブデータを読み込んでそれを**保存した瞬間に**そのデータは**OTRP専用**になります．既存のデータをOTRPに移行する場合はバックアップを取った上で別ファイルとして保存することを強く推奨します．
- データセーブ時に「Readable by standard」ボタンを押して保存するとstandard 122.0で読み書きできる形式で保存されます．この形式では**OTRP固有の情報が失われる**ので注意してください．

# 使用状況の収集について
v24_4から皆さまの使用状況を収集させていただくこととしました．データは個人が特定できないもののみ収集し，統計的な使用状況解析に用います．

現時点での主な収集事項は以下のとおりです．
- 使用バージョン
- 言語設定
- OS
- 使用pak（名前だけ）
- ネットワークモードか
- 起動時間

# ライセンス
OTRPはSimutrans Standardからの派生物ですので，Standardのライセンスである[Artistic License](https://github.com/aburch/simutrans/blob/master/simutrans/license.txt) に従います．OTRPの再配布および改造したものの配布などについては以下の条件下で自由です．
- Artistic Licenseに違反しない条件下で配布してください．
- OTRPを不特定多数（NetSimutrans参加者に配布する等の用途は含まない）に再配布する際は，配布する場所をひめしにご一報ください． twitter: [@OTRPatch](https://twitter.com/OTRPatch)

# おねがい
バグ探しには皆さんのお力が必要です．バグと思われる挙動があればtwitter [@OTRPatch](https://twitter.com/OTRPatch) に報告していただけるとありがたいです．  
特に「ネットワークプレイ」が安定動作するかが確認取れてないので遊んでみて動作状況を教えていただけるとうれしいです．ぜひOTRPでNSを楽しんでみてください．  
現在確認されているバグは[こちらから](https://github.com/teamhimeh/simutrans/projects/2)ご確認いただけます。

[1]:https://twitter.com/shingoushori
[2]:https://twitter.com/hypersimu
