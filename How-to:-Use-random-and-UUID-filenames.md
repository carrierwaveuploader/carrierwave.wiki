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

Note that this technique does not work well with multiple versions. The following example does work with multiple versions and is based on the secure token used for the upload:

```ruby
class AvatarUploader < CarrierWave::Uploader::Base
   def filename
      @name ||= "#{secure_token}.#{file.extension}" if original_filename
   end
   
   private
   
     def secure_token
       ivar = "@#{mounted_as}_secure_token"
       token = model.instance_variable_get(ivar)
       token ||= model.instance_variable_set(ivar, ActiveSupport::SecureRandom.hex(4))  
     end
end
```
See "this Google Groups thread":https://groups.google.com/d/topic/carrierwave/PWb5OYNhiV8/discussion for a discussion on other possible workarounds. 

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
