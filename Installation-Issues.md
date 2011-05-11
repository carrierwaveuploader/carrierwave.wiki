### Ruby 1.9 & ImageMagick
http://stackoverflow.com/questions/2838307/why-is-this-rmagick-call-generating-a-segmentation-fault

for homebrew users:
`brew install -f imagemagick --disable-openmp`

I had to uninstall the old one and delete my cache as well before the above command would work.

brew remove imagemagick

Remove the cache (rm -rf):
`brew --cache imagemagick`

`brew install -f imagemagick --disable-openmp`
