# 下地となるソースコードの生成
SpringBootでは、「依存を追加するだけで使用可能になる」という特性を利用して、  
予め使用したい機能を有効化した上で、MavenArchetypeの仕組みで雛形ソースの生成が可能になっています。
* [SpringInitializrでのSpringBoot雛形ダウンロード - http://qiita.com](http://qiita.com/aono-masashi/items/a0045d8dc7ea8f106cdf)

上記SpringInitializrがその雛形生成サイトです。  
ビルドツール、基本言語、バージョン、パッケージなども指定可能となっています。  
また、SpringInitializr自体がオープンソースとなっており、フォークして自社内で立ち上げれば社内専用雛形生成サイトが構築可能です。  
LINE社では実際社内Initializrが立ち上がっており、ベストプラクティスをフンダンに盛り込み、社で開発したユーティリティ等も選択可能としているそう。

* [1.x系のSpringBootでThymeleaf3を使うには - http://qiita.com](http://qiita.com/kazuki43zoo/items/da64a68b9805e512cdc9)

以前説明会で申し上げたとおり(笑)、Thymeleafでは2と3で大きく使い勝手が異なる。  
それにもかかわらず、SpringBootの1.x系の依存にあるバージョンは2系となっている。  
これについては、上記サイトを参考にしてMavenのPropertiesで指定されたバージョンを上書き、  
またapplication.propertiesにてThymeleafのプロパティを指定してあげるだけで3系が使用できる。  

