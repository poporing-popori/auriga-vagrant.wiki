# MacでのROクライアントインストール & 実行方法
## WineHQのインストール
Macでは[WineHQ](https://www.winehq.org/)を使ってROのクライアントを実行することが出来ます。  
ROを動作させるために、まずはWineHQとそれに付随するものインストールしましょう。  
下記コマンドで簡単にインストールが行えます。  
```
$ brew cask install xquartz
$ brew install wine
$ brew install winetricks
```
※xquartzのインストールに時間がかかりますが、気長に待ちましょう。  

## winetricksを使ってROが依存しているモジュールのインストール
ROで利用している依存モジュールのインストールをwinetricks経由でインストールします。  
下記コマンドでインストールが行えます。  
```
$ winetricks d3dx9
$ winetricks d3dx10
$ winetricks d3dx11
$ winetricks directmusic
$ winetricks dsound
$ winetricks allfonts
$ winetricks vcrun6
$ winetricks vcrun2005
$ winetricks vcrun2008
$ winetricks vcrun2010
$ winetricks vcrun2012
$ winetricks vcrun2013
$ winetricks vcrun2015
```
※allfontsのインストールに時間がかかります。

## ROのインストール
### インストーラダウンロード
まずは下記URLからkRO,jROのインストーラをダウンロード  
kRO:  
[kROクライアントインストーラ](https://www.nickyzai.com/?p=kro)

jRO:  
[jROインストーラ](http://cldownload.gungho.jp/ro/RAG_SETUP.exe)

### ROのインストール
ダウンロードしたkRO,jROのインストーラをそれぞれ実行します。  
下記コマンドでインストーラを起動することが出来ます。  
kRO:  
```
$ wine {kROのインストーラパス}
```

jRO:  
```
$ wine {jROのインストーラパス}
```

起動するとインストール先を求められるので、下記パスを指定してください。  
`/Applications/RagnarokOnline/kRO`  
`/Applications/RagnarokOnline/jRO`

### パッチ当て
kROのクライアントとjROのクライアントでパッチの当て方が異なります。  
それぞれのパッチ当て方法を以下に記載するので、実行してください。  
```
$ wine /Applications/RagnarokOnline/kRO/rsu-kro-renewal-lite.exe
$ wine /Applications/RagnarokOnline/jRO/Ragnarok.exe /repak
```

## ローカル環境用のクライアントを構築
最新のパッチが当たっていることを前提にして記載します。  
- 下記コマンドを実行してローカル環境用のディレクトリを作成
```
$ cp -rp /Applications/RagnarokOnline/kRO /Applications/RagnarokOnline/local
$ cp -rpf /Applications/RagnarokOnline/jRO/data.grf /Applications/RagnarokOnline/local
```

- 2015-05-13aRagexeを下記からダウンロード  
[2015-05-13aRagexe](https://mega.co.nz/#!Q4RgmYSQ!dhZcOZJ_QPoPnphXnWPQejv10GCGkju12NYSw5-xyIQ)  

- NEMOパッチャーをダウンロード
```
$ wget https://github.com/MStr3am/NEMO/archive/master.zip
$ unzip master.zip NEMO
```

- NEMOパッチャーを起動して2でダウンロードしてきたクライアントにパッチを当てる
```
$ wine NEMO/NEMO.exe
```

- パッチを当てたRagexeをローカル環境用ディレクトリに移動
```
$ mv {patched_2015-05-13aRagexe} /Applications/RagnarokOnline/jRO/data.grf /Applications/RagnarokOnline/local/
```

- DATA.ini等の用意をする

- クライアントの実行
```
$ wine /Applications/RagnarokOnline/local/{patched_2015-05-13aRagexe}
```