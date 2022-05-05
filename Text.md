# Why use Text()
### Text() allow you to add text on your interface.
#How to use Text()
## Instance
### I recommend you to use class object
`self.text = GTlib.Text(x,y,w,h,text)`

here parameter design : `x` position, `y` position, `w` weight, `h` height, `text` the text to display

Additional argument : `data` to stock what you want, `color` for the text color, `font` for the text size, type `pygame.font.Font(None, text_size)` with `text_size` an integer, or type `pygame.font.SysFont("font", text_size)` with `font` a string and `text_size` an integer.