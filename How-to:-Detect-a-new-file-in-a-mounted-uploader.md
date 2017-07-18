In some situations, it might be necessary to execute code when a new file has been assigned to a mounted uploader, before saving the model. 

```ruby
class User < ActiveRecord::Base
  mount_uploader :avatar, AvatarUploader

  def avatar=(obj)
    super(obj)
    # Put your callbacks here, e.g.
    self.moderated = false  
  end
end
```

ps: Does not seem to work 