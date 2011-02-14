If you want to track the "dirty?" state of the upload column you can check the state of the cache.  

    @user.avatar.cached?.present? # means dirty?

A column is said to be dirty if it has been changed but not yet saved to persistence. In our case a file was uploaded (cached) but not yet "saved" to configured storage (filesystem, s3 etc)