```
sudo yum install nginx
nginx -v
sudo vim /etc/nginx/nginx.conf
# 設定ファイル編集
sudo yum -y install gcc-c++ openssl-devel git readline-devel
mkdir ~/.rbenv
git clone https://github.com/rbenv/rbenv.git ~/.rbenv
mkdir ~/.rbenv/plugins ~/.rbenv/plugins/ruby-build
git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
cd ~/.rbenv/plugins/ruby-build
sudo ./install.sh
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
source ~/.bash_profile
rbenv install 2.4.2
rbenv rehash
rbenv global 2.4.2
ruby -v
which ruby

sudo mkdir -p /var/www/bookshelf-web
cd /var/www/bookshelf-web
sudo gem install bundler --no-rdoc --no-ri
sudo rbenv rehash
sudo bundle init
sudo bundle install --path vendor/bundle
sudo yum install postgresql-devel
sudo yum install postgresql-server
sudo gem install pg
```