# CKANインストールハンズオン

1. 事前準備
   
   設定変更用テキストエディタとしてEmacsをインストールしてパッケージのアップデートを行います。viを使う場合は Emacsのインストールは必要ありません。
   
   ```bash
   $ sudo yum -y install emacs
   $ sudo yum -y update
   ```
   
   日本語の設定を行います。
   
   ```bash
   $ sudo localectl set-locale LANG=ja_JP.utf8
   $ source /etc/locale.conf
   $ date
   ```
   
   タイムゾーンの設定を行います。
   
   ```bash
   $ sudo timedatectl set-timezone Asia/Tokyo
   $ timedatectl status
   ```
   
   ルートでSSHできないように設定します。
   
   ```bash
   $ sudo emacs /etc/ssh/sshd_config
   
   以下の行を設定
   PermitRootLogin no
   ```
   
   wheelグループのユーザー以外がsuできないように設定します。
   
   ```bash
   $ sudo emacs /etc/pam.d/su
   
   以下の行をコメントアウト
   auth            required        pam_wheel.so use_uid
   ```
   
   SELinuxはデフォルトで無効になっています。
   
   FirewallはEC2のセキュリティグループで設定します。
   

2. パッケージインストール
   
   必要なパッケージのインストールを行います。
   
   ```bash
   $ sudo yum -y install git git-core gcc gcc-c++ cmake automake gmp-devel boost rpm-build libxslt-devel libxml2-devel zlib-devel libffi-devel java-1.8.0-openjdk
   $ amazon-linux-extras install redis6 nginx1
   ```

3. ユーザーの追加
   
   CKANとApache Solr用のグループとユーザーを作成します。
   
   ```bash
   $ sudo groupadd -g 5000 ckan
   $ sudo groupadd -g 8983 solr
   $ sudo useradd -g 5000 -u 5000 ckan
   $ sudo useradd -g 8983 -u 8983 solr
   ```

4. Apache Solrインストール
   
   Apache Solr 8.11.1をダウンロードしてインストールします。
   log4jの脆弱性対応済みの最新バージョンを利用しましょう。
   
   ```bash
   $ su -
   # curl http://ftp.jaist.ac.jp/pub/apache/lucene/solr/8.11.1/solr-8.11.1.tgz -o solr-8.11.1.tgz
   # tar xzvf solr-8.11.1.tgz
   # cd solr-8.11.1/bin
   # ./install_solr_service.sh /root/solr-8.11.0.tgz
   ```
   
   実際のメモリサイズに合わせてJavaのヒープサイズを調整します。
   
   ```bash
   # emacs /etc/default/solr.in.sh
   SOLR_HEAP="1024m"
   ```
   
   CKAN用のSolrコアを作成します。
   
   ```bash
   # su - solr
   $ cd /opt/solr/bin
   $ ./solr create -c ckan_default
   $ exit
   ```
   
   サービスを自動起動にします。
   
   ```bash
   # /sbin/chkconfig solr on
   ```
   
   ダウンロードファイルを削除します。
   
   ```
   # rm /root/solr-8.11.1.tgz
   # rm -fR /root/solr-8.11.1
   ```
   
   CKAN用のコアの設定を行います。
   
   ```bash
   # emacs /var/solr/data/ckan_default/conf/solrconfig.xml
   ```
   
   CKAN用のスキーマをコピーします。
   
   
   
   
   

5. PostgreSQLインストール初期化します。
   
   PostgreSQLの9.6をインストールします。
   
   ```
   $ su -
   # sudo amazon-linux-extras install postgresql9.6
   # sudo yum install postgresql-server postgresql-devel postgresql-contrib
   ```
   
   ```bash
   # export PGSETUP_INITDB_OPTIONS="--encoding=UTF-8 --no-locale"
   # postgresql-setup initdb
   ```
   
   サービスの設定を行います。
   
   ```bash
   systemctl enable postgresql.service
   # systemctl start postgresql.service
   ```
   
   CKAN用のデータベースを作成します。
   
   ```bash
   # su - postgres
   $ createuser -S -D -R -P ckan_default
   $ createdb -O ckan_default ckan_default -E utf-8
   $ exit
   ```
   
   セキュリティの設定を行います。
   
   ```bash
   # emacs /var/lib/pgsql/data/pg_hba.conf
   local   all         postgres                          ident
   local   all         all                               md5
   # IPv4 local connections:
   host    all         all         127.0.0.1/32          md5
   # IPv6 local connections:
   host    all         all         ::1/128               md5
   ```

6. Python3インストール
   
   Amazon Linux2では、Pyton2がインストールされていますが、追加でPython3をインストールして、デフォルトをPython3に変更します。
   
   ```bash
   $ sudo yum install python3 python3-devel python3-pip policycoreutils-python
   ```
   
   現在のPythonのバージョンを確認します。
   
   ```bash
   $ python -V
   ```
   
   python2へのシンボリックリンクを削除して、python3へのシンボリックリンクを追加します。
   
   ```bash
   $ sudo rm /usr/bin/python
   $ sudo ln -s /usr/bin/python3 /usr/bin/python
   
   $ sudo rm /usr/bin/python-config
   $ sudo ln -s /usr/bin/python3-config /usr/bin/python-config
   ```
   
   pipについても追加でシンボリックリンクを作成します。
   
   ```bash
   $ sudo ln -s /usr/bin/pip3 /usr/bin/pip
   ```
   
   作成したシンボリックリンクを確認します。
   
   ```bash
   $ python -V
   $ pip -V
   ```
   
   ※注意事項
   
   python3のシンボリックリンクに変更すると、yumが動かなくなります。
   
   追加でパッケージをインストールする場合は、python2に戻してください。

7. CKANインストール
   
   CKANのインストール用のフォルダを作成します。
   
   ```bash
   # su - ckan
   $ mkdir -p /opt/ckan/default
   ```
   
   CKAN用のpython仮想環境を作成します。
   
   ```bash
   $ python -m venv /opt/ckan/default
   ```
   
   仮想環境を有効にします。
   
   ```bash
   $ . /opt/ckan/default/bin/activate
   ```
   
   pipでCKANのインストールを行います。
   
   ```bash
   (default)[ckan]$ pip install setuptools==44.1.0
   (default)[ckan]$ pip install --upgrade pip
   (default)[ckan]$ pip install -e 'git+https://github.com/ckan/ckan.git@ckan-2.9.4#egg=ckan[requirements]'
   (default)[ckan]$ pip install uwsgi
   ```
   
   仮想環境を終了します。
   
   ```bash
   (default)[ckan]$ deactivate
   ```

8. CKANの設定
   
   CKANのコンフィグファイルを作成します。
   
   ```bash
   [ckan]$ . /opt/ckan/default/bin/activate
   (default)[ckan]$ cd /opt/ckan/default/bin
   (default)[ckan]$ ckan generate config /opt/ckan/default/src/ckan/ckan.ini
   ```
   
   コンフィグファイルを修正します。
   
   ```bash
   (default)[ckan]$ emacs /opt/ckan/default/src/ckan/ckan.ini
   ```
   
   必要最低限の設定を行います。
   
   ```ini
   ## Database Settings
   sqlalchemy.url = postgresql://ckan_default:XXXXXXXXXX@localhost/ckan_default
   
   XXXXXXXXXXXにはPostgreSQLインストール」で設定したパスワードを入力してください。
   
   ## Site Settings
   ckan.site_url = http://xxxxx.xxxxx.com
   
   xxxxx.xxxxx.comには利用しているホスト名を入力してください。
   SSLを設定する場合はhttps://に変更します。
   
   ## Search Settings
   ckan.site_id = default
   solr_url = http://127.0.0.1:8983/solr/ckan_default
   
   ## Redis Settings
   # URL to your Redis instance, including the database to be used.
   ckan.redis.url = redis://127.0.0.1:6379/0
   
   ## Authorization Settings
   ckan.auth.user_delete_groups = false
   ckan.auth.user_delete_organizations = false
   ckan.auth.create_user_via_web = false
   
   ## Internationalisation Settings
   ckan.locale_default = ja
   ckan.locale_order = ja en
   
   ## Storage Settings
   ckan.storage_path = /var/lib/ckan/default
   ckan.max_resource_size = 100
   ckan.max_image_size = 10
   
   ## Email settings
   email_to = XXXXX@XXXXX.com
   error_email_from = XXXXX@XXXXX.com
   smtp.server = localhost
   smtp.mail_from = XXXXX@XXXXX.com
   ```
   
   アップロード用のフォルダを作成します。
   
   ```bash
   (default)[ckan]$ sudo mkdir -p /var/lib/ckan/default
   ```
   
   データベースを初期化します。
   
   ```bash
   (default)[ckan]$ sudo systemctl start redis
   (default)[ckan]$ sudo systemctl enable redis
   (default)[ckan]$ . /opt/ckan/default/bin/activate
   (default)[ckan]$ ./ckan -c /etc/ckan/default/ckan.ini db init
   (default)[ckan]$ deactivate
   ```
   
   CKANをuwsgiで動かすための設定ファイルを修正します。
   
   ```bash
   [ckan]$ emacs /opt/ckan/default/src/ckan/ckan-uwsgi.ini
   ```
   
   uid、gid、virtualenvを修正します。
   
   ```ini
   [uwsgi]
   
   http            =  127.0.0.1:8080
   uid             =  ckan
   gid             =  ckan
   wsgi-file       =  /opt/ckan/default/src/ckan/wsgi.py
   virtualenv      =  /opt/ckan/default
   module          =  wsgi:application
   master          =  true
   pidfile         =  /tmp/%n.pid
   harakiri        =  50
   max-requests    =  5000
   vacuum          =  true
   callable        =  application
   buffer-size     =  32768
   strict          =  true
   ```

9. Datastoreの設定
   
   CSV、Excel等の表形式のデータをアップロードしたときに、Webブラウザで中身を表示するための、Datastoreの設定を行います。
   
   Datastoreは、CSVやExcelファイルをパースしてRDBに変換することで、本機能を実現しています。
   
   Datastore用のデータベースを作成します。
   
   ```bash
   # su - postgres
   $ createuser -S -D -R -P -l datastore_default
   $ createdb -O ckan_default datastore_default -E utf-8
   ```
   
   CKANユーザーに変更します。
   
   ```bash
   $ exit
   # su - ckan
   ```
   
   Datastore用の設定を行います。
   
   ```bash
   $ emacs /opt/ckan/default/src/ckan/ckan.ini
   ```
   
   ckan.iniにDatabaseとpluginの記載を入力します。
   
   ```ini
   ## Database settings
   ckan.datastore.write_url = postgresql://ckan_default:XXXXXXXXXX@localhost/datastore_default
   ckan.datastore.read_url = postgresql://datastore_default:XXXXXXXXXX@localhost/datastore_default
   
   XXXXXXXXXXXには「Datastore作成」で設定したパスワードを入力してください。
   
   ## Plugins Settings
   # Note: Add ``datastore`` to enable the CKAN DataStore
   #       Add ``datapusher`` to enable DataPusher
   #               Add ``resource_proxy`` to enable resorce proxying and get around the
   #               same origin policy
   ckan.plugins = stats text_view image_view recline_view datastore
   ```
   
   Datastore用のアクセス権の設定を行います。
   
   ```bash
   [ckan]$ . /opt/ckan/default/bin/activate
   [ckan]$ cd /opt/ckan/default/src/ckan
   [ckan]$ ckan -c/opt/ckan/default/src/ckant/ckan.ini datastore set-permissions | sudo -u postgres psql --set ON_ERROR_STOP=1
   [ckan]$ deactivate
   ```

10. Datapusherインストール
    
    Datapusherはリソースをアップロードした時に、自動でdatastoreを作成するサービスです。Datapusherを動かしていない場合は、Webブラウザのリソースの管理画面からボタンを押して、datastoreを作成する必要があります。
    
    Datapusherをインストールするためのpython仮想環境を作成します。
    
    ```bash
    [ckan]$ mkdir -p /opt/ckan/datapusher
    [ckan]$ python -m venv /opt/ckan/datapusher
    ```
    
    Datapusherをインストールします。
    
    ```bash
    [ckan]$ . /opt/ckan/datapusher/bin/activate
    (datapusher)[ckan]$ mkdir /opt/ckan/datapusher/src
    (datapusher)[ckan]$ cd /opt/ckan/datapusher/src
    (datapusher)[ckan]$ git clone https://github.com/ckan/datapusher
    (datapusher)[ckan]$ cd datapusher
    (datapusher)[ckan]$ pip install -U pip
    (datapusher)[ckan]$ pip install -r requirements.txt
    (datapusher)[ckan]$ pip install -r requirements-dev.txt
    (datapusher)[ckan]$ pip install -e .
    (datapusher)[ckan]$ pip install uwsgi
    (datapusher)[ckan]$ deactivate
    ```
    
    CKANの設定ファイルを修正します。
    
    ```bash
    [ckan]$ emacs /opt/ckan/default/src/ckan/ckan.ini
    ```
    
    pluginsの最後にdatapusherを追記して、Datastoreの設定項目をコメントアウトします。
    
    ```ini
    ## Plugins Settings
    ckan.plugins = stats text_view image_view recline_view datastore datapusher
    
    # Make sure you have set up the DataStore
    ckan.datapusher.formats = csv xls xlsx tsv application/csv application/vnd.ms-excel application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
    ckan.datapusher.url = http://127.0.0.1:8800/
    ckan.datapusher.assume_task_stale_after = 3600
    ```
    
    Datapusherをuwsgiで動かすための設定ファイルを修正します。
    
    ```bash
    [ckan]$ emacs /opt/ckan/datapusher/src/datapusher/deployment/datapusher-uwsgi.ini
    ```
    
    uid、gid、virtualenvを修正します。
    
    ```ini
    [uwsgi]
    
    http            =  127.0.0.1:8800
    uid             =  ckan
    guid            =  ckan
    wsgi-file       =  /opt/ckan/datapusher/src/datapusher/deployment/datapusher.wsgi
    virtualenv      =  /opt/ckan/datapusher
    master          =  true
    pidfile         =  /tmp/%n.pid
    harakiri        =  50
    max-requests    =  5000
    vacuum          =  true
    callable        =  application
    buffer-size     =  32768
    ```

11. Supervisordインストールと設定

12. nginx設定

13. CKAN-Harvestのインストール

14. CKAN-DCATのインストール

15. DCAT Harvesterの設定
