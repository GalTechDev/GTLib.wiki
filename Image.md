# How to use Image()
## Instance
### I recomand you tu use class object
`self.image = GTlib.Image(0,0,"path")`
## Drawing
You probably have a draw loop, in this loop add:

`self.image.draw(screen)`

You can also use a pygame sprite group use `self.all_sprites.add(self.background)` after instance, then add `self.allsprites.draw(screen)` in draw loop.

