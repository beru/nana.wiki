Here's how I directly write bitmap memory within nana::paint::graphics.

```c++
using namespace nana;

paint::graphics g(size(width, height));
paint::pixel_buffer pbuffer;
rectangle r;
r.x = 0;
r.y = 0;
r.width = width;
r.height = height;
pbuffer.attach(g.handle(), r);
pixel_color_t* line = pbuffer[0];
size_t lineBytes = pbuffer.bytes_per_line();
memset(line, 0, lineBytes * height);

drawing dw{fm};
dw.draw([&](paint::graphics& graph){
	graph.bitblt(0, 0, g);
});
```
