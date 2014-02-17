Prerequisites:
1. Heroku account
2. Heroku toolbelt

Steps:
1. Install necessary Heroku plugins:
```bash
$ heroku plugins:install git://github.com/ddollar/heroku-config.git
Installing heroku-config... done
$ heroku plugins:install https://github.com/ddollar/heroku-push
Installing heroku-push... done
```
2. Create new Heroku application:
```bash
$ heroku create [app-name]
Creating ancient-springs-2474... done, stack is cedar
http://ancient-springs-2474.herokuapp.com/ | git@heroku.com:ancient-springs-2474.git
```

2. Add necessary plugins: