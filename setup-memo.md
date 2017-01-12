- bundle install で失敗する
  ```
  Fetching gem metadata from https://rubygems.org/..........
Fetching version metadata from https://rubygems.org/..
Fetching dependency metadata from https://rubygems.org/.
Resolving dependencies......
Bundler could not find compatible versions for gem "rails":
  In Gemfile:
    rails (~> 5.0.1)

    quiet_assets was resolved to 1.0.0, which depends on
      rails (~> 3.1)
Bundler could not find compatible versions for gem "railties":
  In Gemfile:
    coffee-rails (~> 4.2) was resolved to 4.2.1, which depends on
      railties (< 5.2.x, >= 4.0.0)

    factory_girl_rails was resolved to 4.8.0, which depends on
      railties (>= 3.0.0)

    jquery-rails was resolved to 4.2.2, which depends on
      railties (>= 4.2.0)

    quiet_assets was resolved to 1.0.1, which depends on
      railties (~> 3.1)

    rails (~> 5.0.1) was resolved to 5.0.1, which depends on
      railties (= 5.0.1)

    rspec-rails was resolved to 3.5.2, which depends on
      railties (>= 3.0)

    sass-rails (~> 5.0) was resolved to 5.0.6, which depends on
      railties (< 6, >= 4.0.0)

    web-console (~> 2.0) was resolved to 2.3.0, which depends on
      railties (>= 4.0)
  ```
  - 対応してないバージョンの gem は一旦削除。 `compass-rails` とか。
- `gem install json -v '1.8.3'`
  - Failed to build gem native extension.
    - 普通に `gem install json` をすれば 2.0.2 がインストールされるが、1.x 系が必要
    - http://qiita.com/shinichinomura/items/41e03d7e4fa56841e654