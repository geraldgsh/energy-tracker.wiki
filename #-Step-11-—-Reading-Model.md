### Create Reading model

```
$ rails generate model reading bedroom: integer study: integer garage: integer living: integer kitchen: integer guest: integer consumption: integer available: integer saved: integer
      invoke  active_record
      create    db/migrate/20200505184926_create_readings.rb
      create    app/models/reading.rb
      invoke    test_unit
      create      test/models/reading_test.rb
      create      test/fixtures/readings.yml
```

