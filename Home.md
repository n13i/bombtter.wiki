# bombtter

*is over capacity.*

<!--
//'''檸檬爆発しろ!　―― [[Twitter / 梶井基次郎:http://twitter.com/kajiimotojiro/statuses/881066098]]'''
//'''is over capacity.'''

//** おしらせ [#oe547a55]
//- 2012/08/06より諸事情により停止しています。
//** おしらせ [#ka5c0943]
//- 平成23年(2011年)東北地方太平洋沖地震に伴う%%停電のため%%回線断のため2011/03/11より停止しております。//((復電しメタル回線は復旧しているようですが光回線が復旧していないようです))
//- 再稼働については未定となっております。ご了承ください。

//----
#contents
-->

## おしらせ
- 2016/10/24 アカウント凍結のため，Twitter上での運用を<del>停止しています</del>終了致しました。長らくご愛顧いただき誠にありがとうございました。

## 何これ
Twitter での「爆発しろ」発言を収集し淡々と post する BOT です。

- <del><http://twitter.com/bombtter></del>
- <del><http://twitter.com/bombtter_long></del>

## 「爆発しろ」について
- 米国発のミニブログサービスである [Twitter](http://twitter.com/) においては、「○○爆発しろ！」と念じると対象を爆発させることができるとされています<sup>[要出典]</sup>。

- [Twitter / TERRAZI](http://twitter.com/TERRAZI/statuses/631215572):

> Twitter独特の言い回し「爆発しろ」の最古は 2007-04-16 17:30:49+09の @yuuki による「今から明日の朝まで夜勤だお！地球爆発しろバカ。」 [http://twitter.com/yuuki/st...](http://twitter.com/yuuki/statuses/29680181)

- bombtter は Twitter 上で流行していた「爆発しろ」という言い回しを受けて、2008 年 3 月に[作成](https://twitter.com/n13i_/statuses/772741639)されました。
- [爆発しろとは - はてなダイアリー](http://d.hatena.ne.jp/keyword/%c7%fa%c8%af%a4%b7%a4%ed)

## しくみ

### 発言捕捉

- [Twitter API](https://dev.twitter.com/docs/api/1.1/get/search/tweets) で検索 (12分間隔)
  - [shin1x1](http://twitter.com/shin1x1) さんによる [Twitter検索](http://twitter.1x1.jp/search/) を利用させていただいておりましたが，調子が悪いようなので 2008 年 12 月下旬より [penguinana](http://twitter.com/penguinana) さんによる [twitter検索](http://pcod.no-ip.org/yats/) を利用させていただいて~~おります~~いました。
  - [Net::Twitter](http://search.cpan.org/perldoc?Net::Twitter) で (protected でない) followers の最新ステータスを取得していましたが，Twitter 側でキャッシュされるなど取りこぼしが多いため中止しました。
  - [Net::Jabber](http://search.cpan.org/perldoc?Net::Jabber) で (protected でない) followers のステータスを IM 経由で受信することで捕捉から爆発報告までのラグの大幅な低減に成功し「bombtter RapidBomb テクノロジ」などと称して一人悦に入るなどしておりましたが，IM が利用できなくなったため中止しました。
  - http://twitter.com/home のスクレイピングにより followers の発言を取得しておりましたが，[Twitter のサービス利用規約](http://twitter.com/tos)において事前の承諾のないスクレイピングが禁止されたため，2009/10/03 以降中止しています。


### 対象検出

- 正規表現と [MeCab](http://mecab.sourceforge.net/) で適当に抽出


### 報告
- [Net::Twitter::Lite](http://search.cpan.org/perldoc?Net::Twitter::Lite) で [Twitter / bombtter](http://twitter.com/bombtter) および [Twitter / bombtter_long](http://twitter.com/bombtter_long) に post (6 分間隔)
  - 投稿数・投稿頻度を減らす為，2009/10/12 より 2 アカウントに分離しました。

## FAQ

### 自分の「爆発しろ」発言を bombtter に載せたくない場合
- 「爆発しろ」の後ろに -b があると bombtter に載らなくなります。(2008/04/20)
- -b の後ろに何か文字列があっても大丈夫です。(*Tw* とか _TL_ とか)
- 「爆発させて友達に噂されると恥ずかしいし・・・」という方はぜひお試し下さい。

### 爆発回数表示対象について
- 作者の独断と偏見により追加しています。
- 「アレがカウントされないのはおかしい」「アレのカウントはやめてほしい」などご意見ございましたら [@n13i_](http://twitter.com/n13i_) までお伝えください。

### フォロー返しについて
- 現在，bombtter/bombtter_longからのフォロー返しは行っていません。
  - これは，以前行っていたフォロワーのタイムラインを取得する処理が不要になったためです。

### 反応してくれません
- 過度なリクエストを行うと，しばらくスルーされます。
- BOTによる投稿と思われるリクエストもスルーされます。
- 小心者の作成者が夜眠れなくなりそうなワードを含むリクエストもスルーされます。
- その他の捕捉漏れは作成者の不徳の致すところであります。

## 不具合等について
- [@n13i_](http://twitter.com/n13i_) までお伝えください。
- もしくは「○○を××しない @bombtter 爆発しろ！」などと post していただいても結構です。
- [@bombtter_status](http://twitter.com/bombtter_status) に更新状況や混雑状況を投稿しています。こちらもご覧ください。

## 不具合
http://labs.m2hq.net/bombtter/bugs

## To Do
- 誤爆を減らす
- 不発を減らす
- http://labs.m2hq.net/bombtter/20091011

## 関連ツール / 自作

- [bombcloud](http://labs.m2hq.net/bombtter/bombcloud/)
  - よく爆発しているものと、それを爆発させた post を表示します。
    - 最近調子が悪いです。そのうちなんとかします。(2008-09-13)
    - 少しなんとかしました。(2008-12-07)

- [Twitter / bombtter_raw](http://twitter.com/bombtter_raw)
  - 何かにお使いください。
    - 昨今の Twitter 投稿規制等に鑑み，現在 Twitter 以外の場所での公開を検討中です。(2009-10-15)

## 関連ツール / 他作

- [爆発しろ！装置](http://hhiro.net/bakuhatsu/)
  - [H.Hiro](http://twitter.com/h_hiro) さんによる爆破ツールです。[FMAction](http://twitter.com/FMAction) さんの[しょきょたん](http://syokyotan.net/)を使って実際に「爆発しろ！」発言を爆破することができます。

- [爆発物処理 by bombtter : XPathGraph](http://xpath.kayac.com/graph/5sFJA40S3RG1mw)
  - [XPathGraph](http://xpath.kayac.com/) を用いて [kei-s](http://twitter.com/kei_s) さんが作られた、bombtter の受け取った「爆発しろ」数のグラフです。

### bombtter のデータを使っていただいている(ように見える) bot
- [てつをbot (tetsuwo_bot) on Twitter](http://twitter.com/tetsuwo_bot)
- [zerotter (zerotter) on Twitter](http://twitter.com/zerotter)
- [[suzakutter (suzakutter) on Twitter](http://twitter.com/suzakutter)
- [迷探偵bot (meitantei_bot) on Twitter](http://twitter.com/meitantei_bot)
- [ロムスカ・パロ・ウル・ラピュタ (muskabot) on Twitter](http://twitter.com/muskabot)
- [霧雨魔理沙(bot) (drizzlebot) on Twitter](http://twitter.com/drizzlebot)
- [zetsubot (zetsubot) on Twitter](http://twitter.com/zetsubot)
- [松岡修造 (matsuokabot) on Twitter](http://twitter.com/matsuokabot)
- [唯一ネ申☆又吉イエス (matayoshi) on Twitter](http://twitter.com/matayoshi)
- [パチュリー (patchouli__) on Twitter](http://twitter.com/patchouli__)
- [ボムガイド (bombguide) on Twitter](http://twitter.com/bombguide)
- [爆発居酒屋 (bomb_izakaya) on Twitter](http://twitter.com/bomb_izakaya)
- [bombtterpack (bombtterpack) on Twitter](http://twitter.com/bombtterpack)

素晴らしいものを作られた皆様に感謝致します。

## 注意事項
- 予告無く休止することがあります。
- 本 BOT による投稿内容はフィクションであり、実在の人物・団体・事件等には一切関係ありません。
- 核関連施設、生命維持装置、その他、人の生命・身体または財産に重大な危険を及ぼすおそれのある設備等を制御するために本 BOT の投稿内容を利用することを禁止します。

## 謝辞
- 発言の収集に [Twitter 検索](http://twitter.1x1.jp/search/) / [twitter検索](http://pcod.no-ip.org/yats/)，優先度決定に [buzztter](http://buzztter.com/ja) を利用させていただいています。感謝致します。
- [Net::Twitter](http://search.cpan.org/perldoc?Net::Twitter) をはじめとする各種 Perl モジュールの作者の方々に感謝致します。
- インターネット上の多くの資料を参考にさせていただきました。有用な情報を公開されている皆様に感謝致します。

## 参考文献
- [[観] Twitter API 仕様書 (勝手に日本語訳シリーズ)](http://watcher.moe-nifty.com/memo/2007/04/twitter_api.html)
- [API Documentation - Twitter Development Talk | Google グループ](http://groups.google.com/group/twitter-development-talk/web/api-documentation)
- [【CGI・Perl】Twitterのステータスを更新する](http://katsubemakito.net/cgiperl/cgi/cat150/nettwitter/twitter-nettwitter.html)
- [正規表現メモ](http://www.kt.rim.or.jp/~kbk/regex/regex.html)
- [Perlメモ/MeCabモジュール - Walrus, Digit.](http://digit.que.ne.jp/work/wiki.cgi?Perl%E3%83%A1%E3%83%A2%2FMeCab%E3%83%A2%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB)
- [HTML::TagCloud - Generate An HTML Tag Cloud - search.cpan.org](http://search.cpan.org/perldoc?HTML::TagCloud)
- [Twitterヘルプ: <b>Twitterの公式コマンドについて</b>](http://jptwitterhelp.blogspot.com/2008/03/twitter_10.html)
- [[プログラミング]北海道開発オフでTwitter botを作ったよ | コマネタ帳](http://iyouneta.blog49.fc2.com/?no=306)
- [PerlでTwitterのBotを作ってみる(IM経由で発言するようにした) - As a Futurist...](http://blog.riywo.com/2008/03/25/123811)
- [XMPP(Jabberのプロトコル)技術メモ — ありえるえりあ](http://dev.ariel-networks.com/column/tech/xmpp)
- [SQLite での ロック - 元祖　サトシのブログ](http://www.randynetwork.com/blog/47)

<!-- since 2008/03/17 -->
