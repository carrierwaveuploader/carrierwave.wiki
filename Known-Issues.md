This is a list of known issues in CarrierWave. If you have the time and ability to help come up with a better solution for these issues, your contributions would be most welcome!

#### Edge case problems when not using the mount_on option in mounted uploaders

As discussed in [[issue 249|https://github.com/jnicklas/carrierwave/issues/249]] and elsewhere, you may encounter problems when not using the _mount_on_ option in a mounted uploader. Due to bug/feature/unexpected behavior in ActiveRecord, when loading records from database using associations it might happen that ActiveRecord tries to assign String value to uploader column. If this happens you need to rename database column (for example use _file_identifier_ instead of _file_) and specify new name as _mount_on_ option when mounting uploader.

#### The output of to_xml doesn't match the output of to_json

See [[issue 337|https://github.com/jnicklas/carrierwave/issues/337]] for details.

#### Install image manipulation libraries first, and then install their associated gems

If you get an error such as "Attachment failed to be processed" ensure that you have installed the relevant image manipulation library before installing the associated gem.

#### Cannot convert multipage PDFs to JPG with RMagick

See [[issue 517|https://github.com/jnicklas/carrierwave/issues/517]] for details. 

#### Ruby 1.9 & ImageMagick

Read this [Stack Overflow page](http://stackoverflow.com/questions/2838307/why-is-this-rmagick-call-generating-a-segmentation-fault) and try uninstalling any prexisting installations and deleting your cache.

```ruby
brew remove imagemagick
brew --cache imagemagick
brew install -f imagemagick --disable-openmp
```

#### ActiveRecord callback ordering

```ruby
# If we have this model
class MyModel < ActiveRecord::Base
  mount_uploader :bam, BamUploader
  ...
  before_save :set_bam
  ...
  def set_bam
    self.bam = File.open("bam")
  end
end

# Then play
m = MyModel.new
m.save

# Result
m.bam # => nil
```

Looks like CarrierWave is doing its magic on before_save and our callback is executed after CarrierWave's. So if we do our business on after_validation, then all is happy.
