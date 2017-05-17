Installing Publify in a sub-URI should work, since this is supported by Rails.

## Letting Publify know about the sub-URI

See http://guides.rubyonrails.org/configuring.html#deploy-to-a-subdirectory-relative-url-root for more information.

## Asset compilation

Be aware that you also need to tell Rails about the relative URL root during asset compilation. For example, if you are using Capistrano, you need to follow the following instructions: https://gist.github.com/jrochkind/2161449#if-you-deploy-at-a-suburi-instead-of-document-root

If you have already compiled assets, attempts to recompile will not result in new files being generated with the new relative URL root. You will first need to clobber the existing assets and then recompile.