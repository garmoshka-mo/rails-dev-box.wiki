```
sudo apt-get -y install postgresql

sudo su

echo '
host    all             all             0.0.0.0/0            md5' >> /etc/postgresql/9.4/main/pg_hba.conf
echo "
listen_addresses='*'" >> /etc/postgresql/9.4/main/postgresql.conf

psql -c "CREATE USER vagrant WITH PASSWORD 'vagrant';"

sudo service postgresql restart
```