## インストール

Gemfileに以下の行を追加します。

```ruby
gem 'enju_bookmark', '~> 0.3.1'
```

`app/models/user.rb`を以下のように変更します。

```ruby
class User < ActiveRecord::Base
  # 中略

  include EnjuSeed::EnjuUser
  include EnjuBookmark::EnjuUser # 追加
end
```

以下のコマンドを実行し、アプリケーションを再起動します。

```
$ bundle install
$ bundle exec rake enju_bookmark_engine:install:migrations RAILS_ENV=production
$ bundle exec rake db:migrate RAILS_ENV=production
```