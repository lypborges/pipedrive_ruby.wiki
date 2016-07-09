## Installation

Add this line to your application's Gemfile:

```ruby
gem 'pipedrive_ruby'
```

And then execute:

    $ bundle

Or install it yourself as:

    $ gem install pipedrive_ruby --pre

Now you can call 

`client = PipedriveRuby::PipedriveClient("YOUR_API_TOKEN")`

or you can include in your class

```
class MyClass
  include PipedriveRuby
  
  puts PipedriveClient("YOUR_API_TOKEN").deals.all

end
```

this will give you a PipedriveClient and you can call 

`client.deals` will give you a Deals resource an then you can call the implemented methods like

`client.deals.all`it will return a JSON