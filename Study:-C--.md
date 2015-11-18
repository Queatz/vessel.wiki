## Basic Game Loop

##### C++
```c++
#include <scge/scge.hpp>

int main(int argc, char** argv) {
	// open a window
	scge::Window window("Hello World");

	// here is our main loop
	while(!window.key("escape")) {
		// check for key presses and other events
		scge::poll();
	}
}
```

##### Vessel
```python
:scge

main {
	# open a window
	window: scge.Window "Hello World"

	# here is our main loop
	{
		# check for key presses and other events
		scge poll
	} until { window key 'escape' }
}
```