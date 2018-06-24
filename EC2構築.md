```
sudo su -
useradd deploy
passwd deploy
exit
su - deploy

sudo yum install nginx
nginx -v
sudo vim /etc/nginx/nginx.conf
# nginx設定ファイル編集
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
sudo visudo
# 権限設定
sudo yum install -y libffi-devel openssl-devel
rbenv -v
sudo rbenv install 2.4.2
sudo rbenv rehash
sudo rbenv global 2.4.2
which ruby
ruby -v

sudo mkdir -p /var/www/bookshelf-web
sudo chown ec2-user:ec2-user -R /var/www/bookshelf-web
cd /var/www/bookshelf-web
rbenv exec gem install bundler
rbenv rehash
rbenv exec bundle init
rbenv exec bundle install --path vendor/bundle
sudo yum install postgresql-devel
sudo yum install postgresql-server
rbenv exec gem install pg
rbenv rehash

sudo /sbin/service postgresql initdb
sudo /sbin/service postgresql start

sudo vim ~/.ssh/config
# ssh設定ファイル編集
chmod 600 ~/.ssh/config

echo 'export DB_HOST="DB接続先"' >> ~/.bash_profile
echo 'export DB_USERNAME="実行ユーザー名"' >> ~/.bash_profile
echo 'export AWS_ACCESS_KEY_ID="アクセスキー"' >> ~/.bash_profile
echo 'export AWS_SECRET_ACCESS_KEY="シークレットアクセスキー"' >> ~/.bash_profile
echo 'export S3_BUCKET_NAME="本画像"' >> ~/.bash_profile
echo 'export APP_ID="facebookアプリID"' >> ~/.bash_profile
echo 'export APP_SECRET="facebookシークレットキー"' >> ~/.bash_profile
source ~/.bash_profile

sudo su -
useradd deploy
passwd deploy
exit
su - deploy
```