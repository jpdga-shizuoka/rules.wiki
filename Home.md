Welcome to the rules wiki!


* [How to set up HTTPS on localhost for macOS](https://medium.com/@jonsamp/how-to-set-up-https-on-localhost-for-macos-b597bcf935ee)
```
$ http-server dist/rules/ -a localhost --ssl --cert ~/.localhost-ssl/localhost.crt --key ~/.localhost-ssl/localhost.key
Starting up http-server, serving dist/rules/ through https
Available on:
  https://localhost:8081
Hit CTRL-C to stop the server
```