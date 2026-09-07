Getting started is easy! We can have an app running in a few minutes.

1. Create your project directory `mkdir my_app && cd myapp`
2. Create a `Gemfile` file and add the following contents:
```ruby
# frozen_string_literal: true

source "https://rubygems.org"

gem "stir_fry"
gem "puma"
```
3. Run `bundle install`
4. Add the following to `app.rb`
```ruby
# frozen_string_literal: true
require "stir_fry"

class Layout < StirFry::Component
end

class Home < StirFry::Component
end

class Greet < StirFry::Component
  attr_reader :name
  def initialize(name:, **)
    super
    logger.info("Greeting #{name}")
    @name = name
  end
end

class App < StirFry::App
  get "/", Home
  get "/:name", Greet
  get "/api/:name" do |name:, response:, **|
    response.json({message: "Hello #{name}!"})
  end
end

__END__
@@Layout
<html>
  <body>
    { yield }
  </body>
</html>

@@Home
<Layout>
  <h1>Hello World</h1>
</Layout>

@@Greet
<Layout>
  <h1>Hello {name}!</h1>
</Layout>
```
5. Create a file `config.ru` with the following contents:
```ruby
require_relative "app"

run App
```
6. Run `bundle exec stirfry` and get frying!