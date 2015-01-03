Go to `config/application.rb`:

```ruby
# all these things are already provided
require File.expand_path('../boot', __FILE__)
require 'rails/all'
Bundler.require(*Rails.groups)

module MyRailsApplication
  class Application < Rails::Application

### START OF CHANGES
    # wait for Rails to have loaded all its dependencies. Routing is not yet setup at this point.
    config.after_initialize do
      messages = Queue.new # this is like redis or zero-mq, but it's dead simple.
                           # See also: http://ruby-doc.org/core-2.1.5/Queue.html

      # slack client thread, which will only forwards messages to the other
      # thread
      t = Thread.new do
        url = SlackRTM.get_url token: 'xxxx' # get one on https://api.slack.com/web#basics
        client = SlackRTM::Client.new websocket_url: url
          client.on(:message) do |data|
            if data['type'] == 'message'
              messages << data
            end
          end
        client.main_loop
      end
      t.abort_on_exception = true # will notify us if an exception happens

      t = Thread.new do
        loop do
          msg = messages.pop
          # do something with the slack message. Like storing in db, if you want to log.
      end
      t.abort_on_exception = true # will notify us if an exception happens
    end
  end
### END OF CHANGES
end
```