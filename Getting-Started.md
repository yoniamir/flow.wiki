#### Installation

Add this line to your application's Gemfile:

```ruby
gem "flow"
```

Then, in your project directory:

```shell
$ bundle install
$ rails generate flow:install
```

#### Getting Started

Flow comes with some nice rails generators. You are encouraged to use them!

```shell
$ rails generate flow Foo
  invoke  state
  invoke    rspec
  create      spec/states/foo_state_spec.rb
  create    app/states/foo_state.rb
  invoke  rspec
  create    spec/flows/foo_flow_spec.rb
  create  app/flows/foo_flow.rb
$ rails generate flow:state Bar
  invoke  rspec
  create    spec/states/bar_state_spec.rb
  create  app/states/bar_state.rb
$ rails generate flow:operation MakeTheThingDoTheStuff
  invoke  rspec
  create    spec/operations/make_the_thing_do_the_stuff_spec.rb
  create  app/operations/make_the_thing_do_the_stuff.rb
```

Next: [Flows](Flows)