This is a list of known issues in CarrierWave. If you have the time and ability to help come up with a better solution for these issues, your contributions would be most welcome!

#### Edge case problems when not using the mount_on option in mounted uploaders

As discussed in [[issue 249|https://github.com/jnicklas/carrierwave/issues/249]] and elsewhere, you may encounter problems when not using the _mount_on_ option in a mounted uploader. Due to bug/feature/unexpected behavior in ActiveRecord, when loading records from database using associations it might happen that ActiveRecord tries to assign String value to uploader column. If this happens you need to rename database column (for example use _file_identifier_ instead of _file_) and specify new name as _mount_on_ option when mounting uploader.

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

CarrierWave is doing part of its magic on before_save and our callback is executed after CarrierWave's because its declared later. If we do our business on after_validation or if we declare the before_save callback before calling mount_uploader, then all is happy.

#### Fog and Dots in Bucket Names

To avoid having issues with SSL certificate errors when trying to display images on a webpage, do not use dots in bucket names. An example of a bad bucket name would be "my.s3.bucket", which would result in a url like "https://my.s3.bucket.s3-website-us-east-1.amazonaws.com".  This address would result in an invalid certificate error because Amazon's certificate is only valid for *.s3-website-us-east-1.amazonaws.com. So any bucket name with extra dots will not be valid. 
See issue [Issue 531](https://github.com/jnicklas/carrierwave/issues/531) for more details.

#### remote_url, brackets, question marks and hashes

CarrierWave does its best to interpret the urls it receives from `remote_url`, but this is not always possible. Many characters will be automatically uri encoded, if necessary. But unencoded question marks will always be interpreted as delimiting the query string, unencoded hash marks will always be interpreted as delimiting the hash, and unencoded brackets in the path will always fail. This is because:

1. We can't just gsub brackets out, because they're ok in the query string.
2. We aren't able to tell which part of the URL they occur in, because URI.parse doesn't work on invalid URLs. We'd have to write a URI.parse which is smarter than the one provided by Ruby.

If there are characters other than brackets which are permitted in other parts of the URL, but not in the path, we can't automatically encode those either. For reference, see [RFC 3986](http://tools.ietf.org/html/rfc3986#page-23). In the terms used by RFC 3986, we can't automatically encode general delimiters (gen-delims) not specifically permitted as path characters (aka pchars).