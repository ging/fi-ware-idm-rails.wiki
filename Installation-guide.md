KeyRock is a Rails application. There are [several ways to deploy a Rails application](http://rubyonrails.org/deploy), and there are even PaaS services such as [Heroku](https://www.heroku.com/) that can be used to deploy KeyRock.

# Ubuntu server

In this guide, we explain the process with an Ubuntu server and Capistrano.
You must have an Ubuntu server with ruby and passenger installed.

## Download the code into your work computer

```bash
git clone https://github.com/ging/fi-ware-idm

cd fi-ware-idm
```

## Install capistrano

You must have capistrano installed in your work computer

```bash
gem install capistrano
```

There is an deploy configuration example distributed with the code. Copy and configure it with the details of your Ubuntu server:

```bash
cp config/deploy.example.rb config/deploy.rb
nano config/deploy.rb
```
## Deploy to your server

First, you must initialize the capistrano deploy

```bash
cap deploy:setup
```

Then, you can deploy new code using:

```bash
cap deploy
```