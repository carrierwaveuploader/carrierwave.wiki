The easiest way to do this would be to use a filename definition like this:

```ruby
  def filename
    random_token = Digest::SHA2.hexdigest("#{Time.now.utc}--#{model.id.to_s}").first(20)
    ivar = "@#{mounted_as}_secure_token"    
    token = model.instance_variable_get(ivar)
    token ||= model.instance_variable_set(ivar, random_token)
    "#{model.id}_#{token}.jpg" if original_filename
  end
```

This essentially uses the `mounted_as` attribute of the uploader to ensure the filename remains the same for all versions of a file since the uploader will not change during the processing event.

A sample output would be something like: `76_a9snx8b81js8kx81kx92.jpg` where `76` is the model's id and the other bit is a random SHA2 hex based on the current time and the model's ID (which should generate a fairly unique token).