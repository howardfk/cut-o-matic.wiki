Welcome to the cut-o-matic wiki!

A registation file that will add the plugin to the extensions menu in sketch-up needs to be made one directory higher than the git repository.  The fallowing code is the basic starter with the same name as the project "cut_o_matic".

# cut_o_matic
```ruby
require 'sketchup.rb'
require 'extensions.rb'

module Examples
module cut_o_matic
      unless file_loaded?(__FILE__)
        ex = SketchupExtension.new('Cut List', 'cut_o_matic/main')
        ex.description = 'Woodworking cut tool.'
        ex.version     = '1.0.0'
        ex.copyright   = 'People © 2018'
        ex.creator     = 'Howard & David'
        Sketchup.register_extension(ex, true)
        file_loaded(__FILE__)
      end
    end
  end
```

End of file