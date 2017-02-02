# ■ Ultimate Deadly Encounters ローカライズ
ローカライズにあたってのメモといくつかの注意点を記載する。<br>
（以下、Ultimate Deadly EncountersをUDEと略する）

# ■ ローカライズ環境
## 使用ツール
翻訳には sseTranslator を使用した。また推奨する。<br>
espファイルなら以前のTesVTranslatorでも問題ないが、pexのローカライズはTesVTranslatorだと非常に大変なので。<br>
（pexのローカライズの項に記載する）

* [[MODデータベース] sseTranslator](http://skyrimspecialedition.2game.info/detail.php?id=134)
* [[Nexus] sseTranslator](http://www.nexusmods.com/skyrimspecialedition/mods/134/?tab=1&navtag=http%3A%2F%2Fwww.nexusmods.com%2Fskyrimspecialedition%2Fajax%2Fmoddescription%2F%3Fid%3D134%26preview%3D&pUp=1)

またsseTranslatorのセットアップや使い方は以下を参考にした。

* [TESVTranslatorの導入から使い方まで解説（STRINGSファイルの抽出方法も）](http://nerdhayayo.blog.fc2.com/blog-entry-13.html)
* [ど素人減量ライダー始末記 > いまさらの TESVTranslator](http://mantarou-dengana.cocolog-nifty.com/yosenabe/2015/01/tesvtranslator2.html)
* [sseTranslatorの準備について](http://speakeir.hatenadiary.jp/entry/2016/11/20/215155)

## ローカライズ元
2017/1/30現在のver27.2では、UDEは配布形態が2種類ある。

* BSA Legendary Edition: esp+bsaのみの2ファイル構成
* Legendary Edition Loose Files: esp+pexの数百ファイル構成

pexの翻訳はLoose Files版でないと配布が難しい。そのためLoose Files版を元にローカライズを行った。

# ■ ローカライズ: *.esp
Dataフォルダ直下のSleepingDangers-SandsofTime.espの1ファイルのみ。<br>
以下、翻訳で気を付けた点。

* MODで追加されたアイテムやスキルの翻訳はバニラのテキストを参考にした。
 * [スカイリム 薬一覧](http://www.hayasoft.com/mg_art/skyrim/item_potion.htm)
 * [Skyrim Wiki JP > GameData/Powers](http://wiki.skyrim.z49.org/?GameData%2FPowers)
 * [Skyrim Wiki JP > GameData/Disease(病気)](http://wiki.skyrim.z49.org/?GameData%2FDisease(%C9%C2%B5%A4))
 * [Oblivion 日本語化 Wiki (避難所) > 名詞薬リスト：本編](http://jpmod.oblivion.z49.org/?%CC%BE%BB%EC%CC%F4%A5%EA%A5%B9%A5%C8%A1%A7%CB%DC%CA%D4)

# ■ ローカライズ: *.pex
Data/scriptsフォルダ直下に他のMODを含めて多数のpexが配置される。<br>
特にUDEはpexの数が非常に多く数百ファイルあるため、いくつかの注意事項がある。<br>
以下、翻訳で気を付けた点。

* **pexの翻訳はプログラミングの知識がない場合は手を出さない方がよい。**
 * pexはSkyrimが直接実行するスクリプトであるため、無闇にテキストを変更するとスクリプトが正常に動かなくなってしまう。
 * 編集の可否はsseTranslatorの「Pex解析」で逆コンパイルされた内容を確認しながら選定を行った。
* sseTranslatorでpexを開いて「Pex解析」結果を見ながら、編集してよい項目とpexのxmlを先に作成した。

sseTranslatorの「Pex解析」でのローカライズ判断は以下のように行った。

## メッセージ系 (安全)
[参考: Papyrus による世界の創造 - Skyrim MOD 制作](http://www.ownway.info/Papyrus/memo/debug)

* `debug.Notification("Target is not valid for Controlling")`
 * 画面左上に流れるメッセージ。編集してOK。
 * ただしMODのシステムメッセージは翻訳すると困った時に検索できなくなる。**手順の説明でないものは非推奨とする。**
* `debug.MessageBox("You have disarmed the trap.")`
 * 画面の真ん中に出てくるOKを押すまでゲームが止まるダイアログ。編集してOK。
* `debug.Trace("We were opened by the player", 0)`
 * ゲームには出て来ないログ。翻訳不要。

## プログラムパラメータ系（危険！）

* `::temp1 = akTarget.GetAVPercentage("Health")`
 * ゲーム中のプレイヤーやオブジェクトの体力を取得しているらしい。
 * "Health"を別の文字に変えると動作が変わってしまう。
 * **ヘタするとCTDする。超怖い。**
* `::temp9 = self.ToStringHelper("Basic Trap")`
 * "Basic Trap"に関連するテキストを取得しようとしているらしい。
 * "Basic Trap"を変えるとそもそもちゃんとテキストが取れなくなる。
 * **ヘタするとCTDする。超怖い。**
* `::temp62 = "Teleporter Trap Destroyed: " + ::temp59`
 * もはや何をやっているかは前後のスクリプトを読んで自分の頭で解析しないといけない。
 * **ヘタするとCTDする。超怖い。**
 * ちなみにこの例文では直後に以下のように続くため、編集しても大丈夫かもしれない。
  * `::nonevar = debug.MessageBox(::temp62)`
  * ただしこのあとで変数を全く別の用途で使い回すこともあるため安全と言い切ることはできない。
  * いずれにせよ自己責任。