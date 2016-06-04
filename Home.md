# PSDフォーマットの仕様
[http://www.adobe.com/devnet-apps/photoshop/fileformatashtml/](http://www.adobe.com/devnet-apps/photoshop/fileformatashtml/)

# 注意
* [そもそも公開されている既成のものがあるので、賢者はそちらを使うべき。](https://meltingice.github.io/psd.js/)
* だいぶできていないので、ファイルサイズの大きなPSDや調整レイヤーなどがあるとたぶん死ぬ。

# できているところ
* 大雑把にファイルを読み込んでいる
* compressionMethodがRawかRLEになっているデータなら、普通のレイヤーが通常で置いてあれば描画できる
