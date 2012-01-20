To keep all uploaded files around use an initializer like this:

```ruby
CarrierWave.configure do |config|
  config.remove_previously_stored_files_after_update = false
end
```

If you want to configure that on a per-uploaded basis:

```ruby
class AvatarUploader < CarrierWave::Uploader::Base
  configure do |config|
    config.remove_previously_stored_files_after_update = false
  end

  ...
end
```