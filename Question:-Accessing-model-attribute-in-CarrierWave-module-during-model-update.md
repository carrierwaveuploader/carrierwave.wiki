I am trying to get access a model attribute within a CarrierWave uploader class during a model update.

As I update the model, CarrierWave runs some processes to resize and create versions of the original image.

During that process, I want to access the `default_mat` parameter in the Photo params hash as seen below.

```bash
{
    "utf8"=>"✓",
    "authenticity_token"=>"+yregNfTKmy78MWFSLQc+z7ufjcs8nkdJSJlBdrTIds=",
    "photo"=>{
        "id_num"=>"jh860",
        "default_frame"=>"1",
        "show_bw_conversion"=>"true",
        "rotating_keyword"=>"picture",
        "image"=>#<ActionDispatch::Http::UploadedFile:0x007ff85768b490 @tempfile=#<Tempfile:/var/folders/jt/wm_zgby1701d31fwp0v9n86h0000gn/T/RackMultipart20150104-69760-sac29l>,
        @original_filename="1470.jpg",
        @content_type="image/jpeg",
        @headers="Content-Disposition: form-data; name=\"photo[image]\"; filename=\"1470.jpg\"\r\nContent-Type: image/jpeg\r\n">,
        "image_cache"=>"",
        "is_active"=>"false",
        "title"=>"sdfsdfsdfd",
        "description"=>"<p>sdfsadf</p>",
        "category_ids"=>["", "1"],
        "photographer_id"=>"5",
        "film_type"=>"digital",
        "year_taken"=>"2015",
        "format_id"=>"1",
        "default_mat"=>"1"
    },
    "commit"=>"Add Photo",
    "action"=>"create",
    "controller"=>"photos"
}
```

How do I access the `default_mat` attribute/value from the hash and use in in the CarrierWave uploader class during an update?

```ruby
class ProductImageUploader < CarrierWave::Uploader::Base

  include CarrierWave::MiniMagick
  include CarrierWave::ImageOptimizer

  def frame_photo
    manipulate! do |img|
      # puts "i am trying to access the #{model.default_mat} value"
      mat_frame = MiniMagick::Image.open("http://s3-us-west-2.amazonaws.com/luminoto-modal/fog_black.jpg")
      mat_frame.rotate("90") if img.height > img.width
      result = mat_frame.composite(img) do |c|
        c.compose "Over"    # OverCompositeOp
        c.gravity "Center" # copy second_image onto first_image from (20, 20)
      end
      result.resize "525x525>"
      result
    end
  end
end
```