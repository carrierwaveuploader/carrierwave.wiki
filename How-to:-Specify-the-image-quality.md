If you want to set the image quality, create a file _config/initializers/carrierwave.rb_ with the following content:

```ruby
module CarrierWave
  module RMagick

    def quality(percentage)
      manipulate! do |img|
        img.write(current_path){ self.quality = percentage } unless img.quality == percentage
        # for RMagic >= 5 use
        # img.write(current_path) { |options| options.quality = percentage } unless img.quality == percentage
        img = yield(img) if block_given?
        img
      end
    end

  end
end
```

Now you can use the process _:quality_ in your uploaders:

```ruby
class AvatarUploader < CarrierWave::Uploader::Base
  include CarrierWave::RMagick
  
  version :thumb do
    process :resize_to_fit => [100, 100]
    process :quality => 100 
  end
end
```

# Change quality with MiniMagick

```ruby
# put this in config/initializers/carrierwave.rb
module CarrierWave
  module MiniMagick
    def quality(percentage)
      manipulate! do |img|
        img.quality(percentage.to_s)
        img = yield(img) if block_given?
        img
      end
    end
  end
end
```

```ruby
class ImageUploader < CarrierWave::Uploader::Base
  include CarrierWave::MiniMagick

  process :quality => 85

  version :medium do
    process :quality => 85
  end
end
```