# How to speedup appending items into a listbox?

You can use nana::listbox::auto_draw method for this purpose.

http://nanapro.org/en-us/help/widgets/listbox.htm
> When an operation was performed, listbox should redraw for the updated state. But in some situations, it is no need to do that.For example, appending items in a loop performs redraw for each appending operation, it may cause low efficient. By using auto_draw(), we can avoid it, call auto_draw(false) before loop and call auto_draw(true) after loop.

So unneeded drawing is the reason why appending items into listbox is slow.

Here's the code example.
```c++
listbox.auto_draw(false);
// a lot of operations in here...
// ...
// ...
listbox.auto_draw(true);
```

I think adding two lines of code is tedious and prone to bugs. So instead, I would write in this way.
```c++
NANA_LISTBOX_AUTO_DRAW_AT_SCOPE_EXIT(listbox);
// a lot of operations in here...
// ...
// ...
```

```NANA_LISTBOX_AUTO_DRAW_AT_SCOPE_EXIT``` is a macro. Here's the code.
```c++
#pragma once

#include "utility_scope_exit.h"

#define NANA_LISTBOX_AUTO_DRAW_AT_SCOPE_EXIT(listbox) \
	listbox.auto_draw(false); \
	UTILITY_SCOPE_EXIT([&]{ \
		listbox.auto_draw(true); \
	});
```

I've found scope_exit utility code in stackoverflow.
```c++
#pragma once

// http://stackoverflow.com/questions/3669833/c11-scope-exit-guard-a-good-idea

namespace detail 
{
	template<typename T>
	class scope_exit {
	public:			
		explicit scope_exit(T&& exitScope)
			:
			exitScope_(std::forward<T>(exitScope))
		{
		}
		scope_exit(const scope_exit&) = delete;
		scope_exit& operator=(const scope_exit&) = delete;

		~scope_exit() {
			try {
				exitScope_();
			}catch(...) {
				;
			}
		}
	private:
		T exitScope_;
	};			

	template <typename T>
	scope_exit<T> create_scope_exit(T&& exitScope)
	{
		return scope_exit<T>(std::forward<T>(exitScope));
	}
}

#define _UTILITY_EXIT_SCOPE_LINENAME_CAT(name, line) name##line
#define _UTILITY_EXIT_SCOPE_LINENAME(name, line) _UTILITY_EXIT_SCOPE_LINENAME_CAT(name, line)
#define UTILITY_SCOPE_EXIT(f) const auto& _UTILITY_EXIT_SCOPE_LINENAME(EXIT, __LINE__) = ::detail::create_scope_exit(f)
```
