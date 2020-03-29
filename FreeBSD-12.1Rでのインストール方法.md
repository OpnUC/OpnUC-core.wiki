# 前提環境

* OS
    * FreeBSD 12.1R
* PHP
    * PHP 7.4
* Webサーバ
    * nginx
* データベース
    * MySQL 5.7

# パッケージのインストール

```
# pkg install git-lite redis nginx \
 mysql57-server \
 php74-composer php74 php74-tokenizer php74-dom php74-xml php74-xmlwriter php74-session \
 php74-pdo_mysql php74-fileinfo php74-pecl-redis
```

# nginxの設定

server セクションをそっくり書き換えます。
プロダクション環境ではSSLの利用を推奨します。

```/usr/local/etc/nginx/nginx.conf
server {
	server_name localhost;
	listen 80 default_server;

	root /usr/local/www/OpnUC-core/public;

	index index.php

	access_log /var/log/nginx/OpnUC-access.log;
	error_log /var/log/nginx/OpnUC-error.log;

	location / {
		try_files $uri $uri/ /index.php?$query_string;
	}

	location ~ \.php$ {
		root /usr/local/www/OpnUC-core/public;
		fastcgi_pass 127.0.0.1:9000;
		fastcgi_index index.php;
		fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
		include fastcgi_params;
	}

	location ~ /\.ht {
		deny all;
	}
}
```

# サービスの有効化

```
# cp /usr/local/etc/php.ini-production /usr/local/etc/php.ini
# sysrc php_fpm_enable="YES"
# service php-fpm start
# sysrc redis_enable="YES"
# service redis start
# sysrc mysql_enable="YES"
# service mysql-server start
# sysrc nginx_enable="YES"
# service nginx start
```

# データベースの作成

MySQLのrootユーザのパスワードは /root/.mysql_secret で確認します。
始めにrootユーザのパスワードを変更する必要があります。

```
# mysql -u root -p
SET PASSWORD for root@localhost=password('SuperSecretPassword');
FLUSH PRIVILEGES;
CREATE DATABASE opnuc;
CREATE USER 'opnuc'@'127.0.0.1' IDENTIFIED BY 'opnuc';
GRANT ALL PRIVILEGES ON opnuc.* TO 'opnuc'@'127.0.0.1';
FLUSH PRIVILEGES;
```

# OpnUCのインストール

```
# cd /usr/local/www/
# git clone https://github.com/OpnUC/OpnUC-core.git
# cd OpnUC-core/
# composer install
# cp .env.example .env
# php artisan key:generate
# php artisan jwt:secret
# php artisan migrate
# php artisan db:seed
# php artisan storage:link
# chmod -R 777 ./storage
# chmod -R 777 ./bootstrap/cache/
```

# cronの設定

内部でスケジュール処理を行うケースがあるため、cronに登録します。

```/etc/crontab
# OpnUC Schedule
* * * * * root /usr/local/bin/php /usr/local/www/OpnUC-core/artisan schedule:run >> /dev/null 2>&1
```

## オプション

オプションと言いつつほぼ必須ですが、Web電話帳のプッシュ通知にLaravel Echo Serverを利用しているため、
そちらを導入します。

### 必要なパッケージのインストール

```
# pkg install npm
```

### Laravel Echo Serverのインストール

Laravel Echo Serverを永続化させる必要があるため、合わせてpm2もインストールします。

```
# npm -g install laravel-echo-server
# npm -g install pm2
# pm2 startup freebsd
# laravel-echo-server  init
? Do you want to run this server in development mode? **No**
? Which port would you like to serve from? **6001**
? Which database would you like to use to store presence channel members? **redis**
? Enter the host of your Laravel authentication server. **http://localhost**
? Will you be serving on http or https? **http**
? Do you want to generate a client ID/Key for HTTP API? **No**
? Do you want to setup cross domain access to the API? **No**
? What do you want this config to be saved as? **laravel-echo-server.json**
Configuration file saved. Run laravel-echo-server start to run server.
# pm2 start /usr/local/bin/laravel-echo-server -- start
```

# デモデータのシード

発着信履歴とWeb電話帳のデモデータが生成されます。

```
# php artisan db:seed --class=DemoSeeder
```