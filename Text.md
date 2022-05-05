# Why use Text()
### Text() allow you to add text on your interface.
#How to use Text()
## Instance
I recommend you to use class object.

`self.text = GTlib.Text(x,y,w,h,text)`

here parameter design : `x` position, `y` position, `w` weight, `h` height, `text` the text to display

Additional argument : 

`data` to stock what you want (don't interact with the visible text) , 

`color` for the text color, 

`font` for the text size, type `pygame.font.Font(None, text_size)` with `text_size` an integer, or type `pygame.font.SysFont("font", text_size)` with `font` a string and `text_size` an integer.

`hidden` to hide `rect` of the object, type `bool` : `True` to hide, `False` to show.

## Drawing
You probably have a draw loop; in this loop, add:

`self.text.draw(screen)`

## Additional Function
### set_pos()
`self.text.set_text(x,y)` with `x` an integer that replace the `x` position; `y` an integer that replace the `y` position.

If you want to change only `x` or `y` : `self.text.set_text(x=...)` or `self.text.set_text(y=...)`

### set_text()
`self.text.set_text(new_text)` with `new_text` a string that replace the old text

### get_text()
`self.text.get_text()` to get the text on the screen

### set_data()
`self.text.set_data(new_data)` to set the data value

### get_data()
`self.text.get_data()` to get the data value
