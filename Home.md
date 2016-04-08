# ****Welcome to the hammocks wiki!
vagrant導入手順

vagrant,vertualboxインストール<br>
mac : http://weblabo.oscasierra.net/install-vagrant-onto-macosx/<br>
windows : http://weblabo.oscasierra.net/install-vagrant-onto-windows/<br>

セットアップ<br>

ターミナルを起動して下記のコマンドを入力<br>
cd /home<br>
mkdir vagrant<br>
su (pcのパスワード)<br>
vagrant box add hammocks http://github.com/tommy-muehle/puppet-vagrant-boxes/releases/download/1.1.0/centos-7.0-x86_64.box<br>
vagrant init hammocks<br>

Vagrant fileを削除して自作のVagrantfileを置く<br>
rm -rf Vagrantfile<br>
ファイル配布します

## 内部設定

vagrantにログイン<br>
vagrant ssh<br>
rootでログイン<br>
su  パスワード：vagrant<br>
apacheのユーザー変更<br>

vi /etc/httpd/conf/httpd.conf<br>
66行目付近を修正<br>
User apache -> User vagrant<br>
Group apache -> Group vagrant<br>
95行目付近のコメントアウトを外して下記に変更<br>
ServerName localhost:80<br>
下の方に下記を追加または変更<br>
EnableMMAP off<br>
EnableSendfile off<br>

larvalをgitで落とす
cd /vagrant/hammocks
git init
git remote add upstream {url}
git clone {url}
composer install
composer dump-autoload

シンボリックリンク作成<br>
rm -rf /var/www/html<br>
ln -fs /vagrant/hammocks/public /var/www/html<br>

ブラウザでアクセス
http://hanmmocks.com