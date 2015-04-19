# How to prevent blurry looking window in High-DPI environments?
## Currently information on this page is limited to Windows.

As of now, it seems like nana does not support High-DPI aware GUI. It's just because the implementation does not take account of DPI. Supporting it may require tremendous amount of changes and efforts to the library so users who immediately need High-DPI support in the applications they make probablly should choose different path IMHO.

Putting the code `::SetProcessDPIAware();` prevents blurry looking of a window. But in a High-DPI environment, display area of the window is small according to DPI.
