You can use nana::listbox::auto_draw method for this purpose.

http://nanapro.org/en-us/help/widgets/listbox.htm
> When an operation was performed, listbox should redraw for the updated state. But in some situations, it is no need to do that.For example, appending items in a loop performs redraw for each appending operation, it may cause low efficient. By using auto_draw(), we can avoid it, call auto_draw(false) before loop and call auto_draw(true) after loop.

So unneeded drawing is the reason why appending items into listbox is slow.