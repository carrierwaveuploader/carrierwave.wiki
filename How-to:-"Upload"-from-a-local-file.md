It's easy to "upload" a file programmatically, for test or fixture or seed or scripting purposes.

For instance, do this inside `seed.rb` to create a `Restaurant` instance with a CarrierWave `logo` field:

```ruby
restaurant = Restaurant.create!(name: "McDonald's")
src = File.join(Rails.root, "db/images/mcdonalds_logo.png")
src_file = File.new(src)
restaurant.logo = src_file
restaurant.save!
```
