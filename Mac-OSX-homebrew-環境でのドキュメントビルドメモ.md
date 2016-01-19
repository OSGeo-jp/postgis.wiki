## 関連ライブラリのインストール

### homebrewパッケージのインストール

概ね、以下のパッケージのインストールが必要になると思います。
(厳密に確認したわけではないので、不要なものや足りないものがあるかもしれません...。)
<pre>
brew install gcc postgresql geos gdal sfcgal proj libxml2 json-c pcre sfcgal libxslt docbook docbook-xsl
</pre>

### 追加のインストール

homebrewにはpoxmlのパッケージがないので以下のgitをクローンしてインストールします。
https://github.com/sanak/poxml

<pre>
git clone https://github.com/sanak/poxml
cd poxml
mkdir build
cd build
cmake ../
make
make install
</pre>

## ドキュメントのビルド方法

`doc_ja`ブランチを使用します。
正しい手順かどうか、確証は持てません...。
<pre>
git checkout doc_ja
export XML_CATALOG_FILES=/usr/local/etc/xml/catalog
./autogen.sh
./configure --with-projdir=/usr/local --with-jsondir=/usr/local/opt/json-c --with-pgconfig=/usr/local/bin/pg_config --with-xsldir=/usr/local/opt/docbook-xsl/docbook-xsl
make
cd doc
make pull-tx
make html
make html-localized
</pre>