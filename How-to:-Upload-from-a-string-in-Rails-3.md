Rails 3 no longer provides a StringIO#original_filename method, so uploading files from a string doesn't work. For example, the following worked in Rails 2:

```ruby
StringIO.new("foobar").original_filename # => "stringio.txt"
```

But in Rails 3, we see this error:

```ruby
StringIO.new("foobar").original_filename NoMethodError: undefined method original_filename for StringIO
```

The quick and dirty solution is to add the following in an initializer: 

```ruby
StringIO.class_eval { def original_filename; "stringio.txt"; end }
```
