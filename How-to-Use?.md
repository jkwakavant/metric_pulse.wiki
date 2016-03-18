# Getting started
`MetricPulse` is a lightweight ruby gem to collect custom metrics and pulse them to desired endpoints. Details can be found at: [MetricPulse Documentation](https://docs.google.com/document/d/1ZzGMWzlso3y16DEbEc0I7efwhtI5dEEObkqJN7dy_Hk/edit)

# Rails integration
1. Integration test branch: https://github.com/avantcredit/avant-basic/tree/custom_metric_test
2. Prerequisites (to use NewRelic and Honeybadger):
 * Place `newrelic.yml` under `config/`
 * Set up new relic license key in your `~/.bash_rc`

   ````
   export NEW_RELIC_LICENSE_KEY=YOUR_OWN_KEY
   ````

 * Add `metric_pulse` gem in `Gemfile`

   ````
   gem 'metric_pulse', :git => 'https://github.com/jkwakavant/metric_pulse.git'
   ````

 * _**(Optional)**_ Add `NewRelic` initialization (`newrelic.rb`) under `config/initializers/`

    ````ruby
    agent = NewRelic::Agent.instance
    NewRelic::Agent.manual_start unless agent.started?
    ````

 * _**(Optional)**_ Add `MetricPulse` initialization files

     * `metric_pulse.yml` under `config/`

        ````yaml
        --- 
        routing_keys:
          - new_relic_logger
          - honeybadger_logger
        allowed_keys:  
          new_relic_logger:
            - error_rate
          honeybadger_logger:
            - error
            - exception
        ...
        ````
 
     * `metric_pulse.rb` under `config/initializers/`

       ````ruby
       conf_yml = File.exists?("#{Rails.root}/config/metric_pulse.yml") ? YAML.load_file("#{Rails.root}/config/metric_pulse.yml") : {}

       unless conf_yml.blank?
         MetricPulse::configure do |c|
           c.routing_keys = conf_yml["routing_keys"]
           c.allowed_keys = conf_yml["allowed_keys"]
           ...
         end
       end
       ````

3. How to use?
Simple, just add the followings in your code:
 * New Relic
   ````ruby
   payload = {key: 'custom_metric_name', value: 'any_value_you_want_to_report_to_new_relic'}
   MetricPulse::Logger::Base.report(payload, "new_relic_logger")
   ````

 * Honeybadger

    ````ruby
    payload = {key: 'types_of_alert', value: 'value_you_want_to_alert_to_honeybadger'}
    MetricPulse::Logger::Base.report(payload, "honeybadger_logger")
    ````

 * Any applicable endpoints: if you do not explicitly specify the endpoint to push your metric, the gem broadcasts the metric to all applicable endpoints.
    
      ````ruby
      payload = {key: 'custom_metric_name', value: 'your_metric_value'}
      MetricPulse::Logger::Base.report(payload)
      ````

4. Example
 * New Relic

   ````ruby
   payload = {key: 'error_rate', value: 100}
   MetricPulse::Logger::Base.report(payload, "new_relic_logger")
   ````

      ![New Relic Custom Dashboard](https://dl.dropboxusercontent.com/u/4671085/Screenshot%202016-03-17%2011.50.28.png)

 * Honeybadger

    ````ruby
    payload = {key: 'exception', value: StandardError.new('this is a metric_pulse gem test')}
    MetricPulse::Logger::Base.report(payload, "honeybadger_logger")
    ````

    ![Honeybadger Screenshot](https://dl.dropboxusercontent.com/u/4671085/Screenshot%202016-03-17%2011.54.43.png)

# Note
1. `metric_pulse` relies on `RabbitMQ` and `bunny` (https://github.com/ruby-amqp/bunny)
2. `new_relic_logger` automatically detects the environment setup and push the metric based on it. You can control the environment using `DEFAULT_ENV` (this is the special environment key for `metric_pulse` only) or `RAILS_ENV` when you start your rails app.
3. As of now, `honeybadger_logger` only reports the exception only when `MetricPulse::Env.env` is set to production.