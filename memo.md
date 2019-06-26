うちの会社で brakeman の unscoped find で見つからない脆弱性があったので、再現できるか試してる。

```
rails new sample
rails db:migrate
rails db:create
rails g scaffold user name:string email:string
rails db:migrate
rails s
rails g scaffold blog title:string body:text user:references
rails db:migrate
rails generate scaffold User::PersonalInformation real_name:string address:string user:references
rails db:migrate
```

`Module::Model`がダメなのかと思ったら、ちゃんとみつかった。

engineとの組み合わせなのかな…。

```
```

engine内のものがみつからない