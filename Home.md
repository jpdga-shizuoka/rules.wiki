
### [Angular CLI v10でPWAを作ってみよう!](https://qiita.com/puku0x/items/a6db78cc67d1eb960384)

* App Shellを組み込み, ビルド, ブラウザで表示
```
$ ng g app-shell --client-project=rules
$ ng run rules:app-shell --configuration=production
$ npx node-static ./dist/rules/browser --spa --port=9000
```

### httpsを使ってローカルでテストする

1. localhost用証明書を用意する
  * [How to set up HTTPS on localhost for macOS](https://medium.com/@jonsamp/how-to-set-up-https-on-localhost-for-macos-b597bcf935ee)
2. テストサーバを立ち上げる
```
$ http-server dist/rules/ -a localhost --ssl --cert ~/.localhost-ssl/localhost.crt --key ~/.localhost-ssl/localhost.key
Starting up http-server, serving dist/rules/ through https
Available on:
  https://localhost:8081
Hit CTRL-C to stop the server
```
3. ブラウザを立ち上げる
```
$ open https://localhost:8080
```