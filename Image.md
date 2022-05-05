# Why use Image()
###  Image() is a simple way to manage image on your interface.
# How to use Image()
## Instance
I recommend you to use class object.

`self.image = GTlib.Image(x,y,"path")`

here parameter design : `x` position, `y` position, `path` of the picture
## Drawing
You probably have a draw loop; in this loop, add:

`self.image.draw(screen)`

You can also use a pygame sprite group. Use `self.all_sprites.add(self.background)` after instance, then add `self.allsprites.draw(screen)` in draw loop.

## Additional Function
### set_pos()
`self.image.set_pos(x,y)` with `x` an integer that replace the `x` position; `y` an integer that replace the `y` position.

### rescale()
`self.image.rescale(size_x,size_y)`

`size_x` and `size_y` are two `int`. They are the new sizes for the image. 
