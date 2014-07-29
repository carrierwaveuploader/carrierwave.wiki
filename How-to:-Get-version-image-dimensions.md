ImageMagick can tell you the dimensions of an image.

## Shelling out manually

```ruby
class LogoUploader < CarrierWave::Uploader::Base 
  # ... 
  version :show do
    # do the processing you need
    process :resize_to_limit => [500, 500]
    # and, here comes the trick, use some processor to access the file generated
    process :get_version_dimensions 
  end

  def get_version_dimensions
    width, height = `identify -format "%wx%h" #{file.path}`.split(/x/) 
  end
  # ...
end
```

## RMagick

If you have enabled RMagick, there's a more direct way to obtain the dimensions (without using the external "identify" program), as well as storing them in your model. As [found on this page](http://code.dblock.org/carrierwave-saving-best-image-geometry) via [Stack Overflow](http://stackoverflow.com/questions/8584365/retrieving-image-height-with-carrierwave):

```ruby
class ImageUploader < CarrierWave::Uploader::Base
  include CarrierWave::RMagick
  # ...
  process :store_geometry
  def store_geometry
    if @file
      img = ::Magick::Image::read(@file.file).first
      if model
        model.width = img.columns
        model.height = img.rows
      end
    end
  end
  # ...
end
```

## MiniMagick

```ruby
class ImageUploader < CarrierWave::Uploader::Base
  include CarrierWave::MiniMagick

  process :store_dimensions

  private

  def store_dimensions
    return unless @file

    width, height = ::MiniMagick::Image.open(@file.file)[:dimensions]

    if model
      model.width = width
      model.height = height
    end
  end
end
```
