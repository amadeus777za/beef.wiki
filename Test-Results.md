### Unit Tests 20 Feb 2018

````
$ bundle exec rake unit
cd test/unit;ruby -W0 ts_unit.rb
Loaded suite BeEF Unit Test Suite
Started
.................................................................................
Finished in 8.122923 seconds.
---------------------------------------------------------------------------------
81 tests, 3815 assertions, 0 failures, 0 errors, 0 pendings, 0 omissions, 0 notifications
100% passed
---------------------------------------------------------------------------------
9.97 tests/s, 469.66 assertions/s
````

### Integration Tests 20 Feb 2018

````
$ bundle exec rake integration
Starting BeEF (wait a few seconds).....................
export DISPLAY=:0; cd test/integration;ruby -W0 ts_integration.rb
Loaded suite BeEF Integration Test Suite
Started
...........................
Finished in 200.145012 seconds.
---------------------------------------------------------------------------------
27 tests, 84 assertions, 0 failures, 0 errors, 0 pendings, 0 omissions, 0 notifications
100% passed
---------------------------------------------------------------------------------
0.13 tests/s, 0.42 assertions/s
````


