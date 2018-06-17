```
sudo yum install nginx
nginx -v
sudo vim /etc/nginx/nginx.conf
# nginx設定ファイル編集
sudo yum install -y gcc-c++ patch readline readline-devel zlib zlib-devel git
cd /usr/local
sudo git clone git://github.com/sstephenson/rbenv.git rbenv
sudo mkdir /usr/local/rbenv/shims /usr/local/rbenv/versions
echo 'export RBENV_ROOT=/usr/local/rbenv' >> ~/.bash_profile
echo 'export PATH=$RBENV_ROOT/bin:$PATH' >> ~/.bash_profile
echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
source ~/.bash_profile
sudo visudo
# 権限設定
sudo mkdir /usr/local/rbenv/plugins
cd /usr/local/rbenv/plugins
sudo git clone git://github.com/sstephenson/ruby-build.git
sudo yum install -y libffi-devel openssl-devel
rbenv -v
sudo rbenv install 2.4.2p198
sudo rbenv rehash
sudo rbenv global 2.4.2p198
which ruby
ruby -v

sudo mkdir -p /var/www/bookshelf-web
cd /var/www/bookshelf-web
sudo gem install bundler --no-rdoc --no-ri
sudo rbenv rehash
sudo bundle init
sudo bundle install --path vendor/bundle
sudo yum install postgresql-devel
sudo yum install postgresql-server
sudo gem install pg
sudo rbenv rehash

sudo vim ~/.ssh/config
# ssh設定ファイル編集
```