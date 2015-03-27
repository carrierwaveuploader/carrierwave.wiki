Whereas other gems such as Paperclip allow you to sham mounted uploaders as Strings, CarrierWave requires actual files.

## Machinist

Here is an example _blueprints.rb_ file:

```ruby
Sham.image { File.open("#{Rails.root}/test/fixtures/files/rails.png") }
User.blueprint do
  avatar { Sham.image }
end
```

EDIT:  
I belive StringIO's also work

## FactoryGirl

Attaching a file to a FactoryGirl object is pretty much identical. 

```ruby
FactoryGirl.define do
  factory :brand do
    name "My Brand"
    description "Foo"
    logo { Rack::Test::UploadedFile.new(File.join(Rails.root, 'spec', 'support', 'brands', 'logos', 'logo_image.jpg')) }
  end
end
```

As far as I can tell the curly braces are required to make FactoryGirl attach it lazily, i.e. whenever the factory is built.

If you only need it available for persisted factories (made with `create`), you can simply do:

```ruby
FactoryGirl.define do
  factory :brand do
    name "My Brand"
    description "Foo"
    after :create do |b|
      b.update_column(:logo, "foo/bar/baz.png")
    end
  end
end
```


## Fabrication

Attaching a file to a Fabrication object can be done in an after_create block:

```ruby
Fabricator(:brand) do
  name "My Brand"
  description "Foo"
  after_create { |brand| brand.file = File.open(File.join(Rails.root,'spec','support','brands','logos','logo_image.jpg')) } # has to exist
end
```

You can also attach a file to Fabrication in Rails 3 like so:

```ruby
Fabricator(:brand) do
  name "My Brand"
  description "Foo"
  file {
    ActionDispatch::Http::UploadedFile.new(
      :tempfile => File.new(Rails.root.join("spec/fixtures/assets/example.jpg")),
      :filename => File.basename(File.new(Rails.root.join("spec/fixtures/assets/example.jpg")))
    )
  }
end
```