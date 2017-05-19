Installing Publify in a sub-URI should work, since this is supported by Rails.

See http://guides.rubyonrails.org/configuring.html#deploy-to-a-subdirectory-relative-url-root for general information about configuring Rails to run in a sub-URI.

Be aware that you also need to tell Rails about the relative URL root during asset compilation. If you're using the Passenger method of running in a sub-URI. The simplest way to do this is to set the `RAILS_RELATIVE_URL_ROOT` environment variable on the server.