# 開発環境  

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

##Migrate  
rake db:migrate RAILS_ENV=development  


# 言語レシピ

## 空判断
1. nil?  
Ruby标准方法  
`nil.nil? #true `  
`"".nil? #false `  
2. empty?  
String，Array等的标准方法。  
`"".empty? #true `   
` [].empty? #true `   
`" ".empty? #false `   
3. blank?  
rails方法  nil? or empty?   
4. present?  
rails方法  !blank?  

ActiveRecord 使用例子  
`@users = User.all`  
`if @users.present?`  
  `  ...`  
`else`  
  `  puts "no users"`  
`end`  

# Class method  
# 特異クラスによるクラスメソッドの定義例  
`class Foo  `  
  `class << self  `  
    `def a_class_method  `  
    `end  `  
    `def another_class_method  `  
      `# 二つ定義しても self つけなくていいから便利！ `  
    `end  `  
  `end  `  
`end  `  