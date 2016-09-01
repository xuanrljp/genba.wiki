# Ruby&Rails

## Bundle
1. Gemfileを生成  
`bundle init`

2. 指定のフォルダにインストール  
`bundle install --path <フォルダ名>`  
例：  
bundle install --path vendor/bundle  
一度上のコマンドを実行すれば、Bundlerはインストール先を記憶するので次回以降は  
`bundle install`  
を実行するだけで毎回vendor/bundleディレクトリにインストールされる  

3. gemパッケージを使用してコマンドを実行  
`bundle exec <gemパッケージのコマンド>`

4. インストール済みのgemパッケージの一覧を表示  
`bundle list`

5. インストール済みのgemパッケージを更新  
`bundle update`



