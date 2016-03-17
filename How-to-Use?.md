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

 * Add newrelic initialization under `config/initializers/`

    ````ruby
    agent = NewRelic::Agent.instance
    NewRelic::Agent.manual_start unless agent.started?
    ````

3. How to use?
Simple, just add the followings in your code:
 * New Relic
   ````ruby
   custom_metric = {}
   custom_metric[:key]   = 'whatever_metric_name'
   custom_metric[:value] = 'any_value_you_want_to_report_to_new_relic'
   MetricPulse::Logger::Base.report(custom_metric, "new_relic_logger")
   ````

 * Honeybadger

    ````ruby
    exception = 'whatever_exception_you_want_to_report_to_honeybadger'
    MetricPulse::Logger::Base.report(exception, "honeybadger_logger")
    ````

4. Example
 * New Relic

   ````ruby
   custom_metric = {}
   custom_metric[:key]   = 'error_rate'
   custom_metric[:value] = 100
   MetricPulse::Logger::Base.report(custom_metric, "new_relic_logger")
   ````

      ![New Relic Custom Dashboard](https://dl.dropboxusercontent.com/u/4671085/Screenshot%202016-03-17%2011.50.28.png)

 * Honeybadger

    ````ruby
    exception = StandardError.new('this is a metric_pulse gem test')
    MetricPulse::Logger::Base.report(exception, "honeybadger_logger")
    ````

    ![Honeybadger Screenshot](https://dl.dropboxusercontent.com/u/4671085/Screenshot%202016-03-17%2011.54.43.png)

# Note
1. `metric_pulse` relies on `RabbitMQ` and `bunny` (https://github.com/ruby-amqp/bunny)
2. `new_relic_logger` automatically detects the environment setup and push the metric based on it. You can control the environment using `DEFAULT_ENV` (this is the special environment key for `metric_pulse` only) or `RAILS_ENV` when you start your rails app.
3. As of now, `honeybadger_logger` only reports the exception only when `MetricPulse::Env.env` is set to production.