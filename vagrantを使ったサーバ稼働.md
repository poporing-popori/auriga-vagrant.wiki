# vagrantを使ったサーバ稼働
vagrantを利用して、Aurigaサーバを構築することが出来ます。これはローカル環境での開発を想定しています。  
初回vagrant起動時、Ansibleでのプロビジョニングが実行されますが、その際DBのcreate、Aurigaのmain.sqlもインポートされます。

# vagrantの構築
下記コマンドでvagrantを取得してください。
```
$ git clone https://github.com/poporing-popori/auriga-vagrant.git
```

## Vagrantfileの変更
vagrantとホストマシンでAurigaのソースコードを共有するため、NFSを利用しています。
この定義はVagrantfileに記載しているので、ホストマシンのAurigaソースディレクトリ適宜変更してください。
変更箇所は下記の"~/auriga"の部分です。
```
config.vm.synced_folder "~/auriga", "/opt/auriga", type: :nfs
```

# vagrantの実行
Vagrantfileを編集したら後は下記コマンドでvagrantが立ち上がります。  
起動途中パスワードが聞かれますが、ホストマシンのrootパスワードを入力してください。
```
$ cd auriga-vagrant
$ vagrant up
```
**初回起動時はUbuntuのBOXを取得するため時間がかかります。**

# vagrantにログインしてAurigaをビルドする
vagrantの起動が完了したら、Aurigaのビルドをしてみましょう。  
`Makefile`の`PACKETVER`を適宜変更し、下記コマンドでvagrantにログイン & Aurigaをビルド出来ます。
```
$ vagrant ssh
$ cd /opt/auriga
$ make sql
```

# Aurigaを起動する
上述したNFSの設定でホストマシンとvagrantはファイル共有が行えます。  
ホストマシンからGRFファイルをvagrantに移しましょう。  
vagrantでAurigaを起動するため以下のSTEPでAurigaの設定を行いましょう。  
1. GRFファイルをvagrantマシンに移す
2. /opt/auriga/conf/grf-files.txtにGRFファイルのパスを設定
3. /opt/auriga/conf/char_auriga.conf内の`char_ip`を以下のように変更
```
char_ip: 192.168.33.10
```
4. /opt/auriga/conf/map_auriga.confの`map_ip`を以下のように変更
```
map_ip: 192.168.33.10
```
**STEP3,4は/opt/auriga/conf/import/ディレクトリに設定しても構いません。**  

ここまで設定すれば後はAurigaを起動するだけです。  
```
$ sh /opt/auriga/auriga-start start
```

これでホストマシンのclientinfo.xmlの接続先を`192.168.33.10`に設定すればvagrant上に起動しているAurigaにアクセスすることが出来ます。