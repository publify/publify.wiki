Installing Publify in a sub-URI should work, since this is supported by Rails.
See http://guides.rubyonrails.org/configuring.html#deploy-to-a-subdirectory-relative-url-root for more information.

Be aware that you also need to tell Rails about the relative URL root during asset compilation. For example, if you are using Capistrano, you need to follow the following instructions: https://gist.github.com/jrochkind/2161449#if-you-deploy-at-a-suburi-instead-of-document-root
