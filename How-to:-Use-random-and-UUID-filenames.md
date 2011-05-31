#### Random filenames

Here's an example uploader that would allow a random filename in an app with ActiveSupport:

```ruby
class AvatarUploader < CarrierWave::Uploader::Base
  def filename
    @name ||= ActiveSupport::SecureRandom.hex
    "#{@name}#{File.extname(original_filename).downcase}" if original_filename
  end
end
```

Note that this technique does not work well with multiple versions. See "this Google Groups thread":https://groups.google.com/d/topic/carrierwave/PWb5OYNhiV8/discussion for a discussion with possible workarounds. You may consider creating a hash based on some attribute of your model that doesn't change, or creating a new attribute that is a random hash set on create that doesn't change and can be used to generate the filename. 

#### UUID filenames

Here's an example uploader that would allow a UUID filename in an app using "securerandom" from ruby 1.9.2:

```ruby
require 'securerandom'
class FileUploader < CarrierWave::Uploader::Base
  storage :file

  def filename
    if model.file_id.blank? # the file_id is the column we "mount_on"
      @filename_uuid ||= SecureRandom.uuid + ".#{file.extension}"
    else
      model.file_id
    end  
  end
end
```
