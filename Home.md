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

