# mysql

## Environment

* Docker
* ``SQL``
* RDBMS: ``MySql``

## Install

## Run mysql

* run mysql command line
``mysql -u root -p``
* change password policy
``SHOW VARIABLES LIKE 'validate_password%';``
``SET GLOBAL validate_password_policy=LOW;``
  * LOW
  * MEDIUM
  * STRONG
* add user
``CREATE USER 'user'@'localhost' IDENTIFIED BY 'password';``
* grant permission for replica status
``GRANT REPLICATION CLIENT ON *.* to user@localhost;``




/// config ///

> Install Puppet

$ sudo apt-get install -y ruby=1:2.7+1 --allow-downgrades
$ sudo apt-get install -y ruby-augeas
$ sudo apt-get install -y ruby-shadow
$ sudo apt-get install -y puppet

> Install puppet lint

$ sudo gem install puppet-lint

> Create SSH key pair

$ ssh-keygen

> Conecto to server

$ ssh -i ~/.ssh/id_rsa user@server



> Disabble password authentication on local machine

```puppet
# changes to the configuration file, disable authentication

file_line { 'Declare identity file':
  path    => '/etc/ssh/ssh_config',
  line    => '    IdentityFile ~/.ssh/school',
  replace => true,
}

file_line { 'Turn off passwd auth':
  path    => '/etc/ssh/ssh_config',
  line    => '    PasswordAuthentication no',
  replace => true,
}
```

> Run puppet code

$ sudo puppet apply ssh_config.pp


> Custom HTTP header on servers

```puppet
# HTTP header response, name X-Served-By, value of the custom HTTP header must be the hostname of the server Nginx is running on
exec { 'update':
  command  => 'sudo apt-get update',
  provider => shell,
}
-> package {'nginx':
  ensure => present,
}
-> file_line { 'header line':
  ensure => present,
  path   => '/etc/nginx/sites-available/default',
  line   => "	location / {
  add_header X-Served-By ${hostname};",
  match  => '^\tlocation / {',
}
-> exec { 'restart service':
  command  => 'sudo service nginx restart',
  provider => shell,
}
```