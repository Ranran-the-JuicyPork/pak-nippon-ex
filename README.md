# pak.nippon extended

(´・ω・｀)ずいぶん昔にらんらんからもらったpak.nippon-Ex(0.2.0)を最新版に対応させよう計画

※※※※※　注意　※※※※※※※

(´・ω・｀)standardのpakを入れてはいけません(特に123.0以降のもの)

(´・ω・｀)起動ができなくなったり、起動できても画像表示しようとしてクラッシュするよ

(´・ω・｀)extended用のmakeobjでpakしろください

## 目的
(´・ω・｀)動作検証が主目的なので理解して？

-64ピクセルサイズのパクセでのUIテスト

-各種機能テスト

-複タイル市内建築物の動作確認
ぷりっ氏曰く、extended(THleaderHによるコード)では壊れているので検証や修正が必要。ブリテンpakには複タイル市内建築物がないので何年も放置されてきた


## 導入方法

### 1. Simutrans extended本体のインストール
pak.nippon-exを実行するにはバージョン14.20以降のSimutrans extendedが必要です。
https://bridgewater-brunel.me.uk/downloads/nightly/

### 2. pak.nipponのインストール
pak.nipponは[Releaseページ](https://github.com/wa-st/pak-nippon/releases)からダウンロードできます。
インストール方法は日本語Wikiの解説
([『pak・アドオンインストール』](http://japanese.simutrans.com/index.php?pak%A1%A6%A5%A2%A5%C9%A5%AA%A5%F3%A5%A4%A5%F3%A5%B9%A5%C8%A1%BC%A5%EB)や
[『Pakセット』](http://japanese.simutrans.com/index.php?Pak%A5%BB%A5%C3%A5%C8))
などを参考にしてください。

### 3. 追加アドオンのインストール
(´・ω・｀)所謂standardのpakには対応していません

(´・ω・｀)extended用のmakeobjでpakしろください


## ライセンス

### pak64に由来するファイルについて

以下のファイルはpak64に由来するファイルです。
利用条件はpak.nippon\license\pak64_licence.txtを参照してください。

- pak.nippon\config\cityrules.tab
- pak.nippon\config\menuconf.tab
- pak.nippon\config\simuconf.tab
- dat\factory\factories.datt
- dat\factory\factory_waste_factories.datt
- dat\factory\power.datt
- dat\factory-food\factories.datt

参照: [SourceForge / simutrans / Code](http://sourceforge.net/p/simutrans/code/HEAD/tree/pak64/)

### その他のファイルについて

waが作成したアドオンについては、MITライセンスに従います。

The MIT License (MIT)

Copyright (c) 2014 wa

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
 
