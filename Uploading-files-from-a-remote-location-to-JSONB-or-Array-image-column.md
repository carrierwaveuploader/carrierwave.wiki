Let say we have an Avatar model with an `image` column of array data type.

To create a new Avatar record with an image

    avatar = Avatar.new
    avatar.remote_image_urls = ['https://image.flaticon.com/icons/png/512/25/25231.png']
    avatar.save

**Note:** We use `remote_image_urls` for jsonb or array data type column while we use `remote_image_url` for string data type column.

Please feel tree to replace `image` to any column name you use to store the file or image. e.g If your Avatar model has a column named `photo`, then you might want to modify the syntax above to `remote_photo_url` and `remote_photo_urls`.

You can dig deeper to its source code [here](https://github.com/carrierwaveuploader/carrierwave/blob/87c37b706c560de6d01816f9ebaa15ce1c51ed58/lib/carrierwave/mount.rb).