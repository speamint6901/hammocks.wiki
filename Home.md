Welcome to the hammocks wiki!
vagrant導入手順

vagrant,vertualboxインストール
mac : http://weblabo.oscasierra.net/install-vagrant-onto-macosx/
windows : http://weblabo.oscasierra.net/install-vagrant-onto-windows/

セットアップ

ターミナルを起動して下記のコマンドを入力
su (pcのパスワード)
vagrant box add hammocks http://github.com/tommy-muehle/puppet-vagrant-boxes/releases/download/1.1.0/centos-7.0-x86_64.box
vagrant init hammocks

Vagrant fileを削除して自作のVagrantfileを置く
rm -rf Vagrantfile
ファイル配布します

