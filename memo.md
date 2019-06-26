うちの会社で brakeman の unscoped find で見つからない脆弱性があったので、再現できるか試してる。

```
$ rails new brakeman_sample
$ cd brakeman_sample
$ rails db:create
$ rails g scaffold user name:string email:string
$ rails g scaffold blog title:string body:text user:references
$ rails generate scaffold User::PersonalInformation real_name:string address:string user:references
$ rails db:migrate
$ rails plugin new admin --mountable
$ cd admin
$ rails g scaffold Memo title:string body:text user:references
$ rails db:migrate
```

