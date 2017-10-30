
### Gem installation
gem 'glee', github: 'userrails/glee'

### Copy all the migrations to base app using following rake task
rake glee:install:migrations
### or even we can run rails db:migrate command on base app to run all migrations including engines, just add following codes on engine
    module Glee
      class Engine < ::Rails::Engine
        initializer "glee", before: :load_config_initializers do |app|
          config.paths["db/migrate"].expanded.each do |expanded_path|
              Rails.application.config.paths["db/migrate"] << expanded_path
          end
        end
      end
    end