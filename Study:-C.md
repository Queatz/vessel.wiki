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

## Get Pixel Color

##### C++ (Window.cpp)
```c++
glm::vec4 Window::pixel(glm::ivec2 a, const char * f) {
	int w, h;
	
	glfwMakeContextCurrent(win);
	glfwGetWindowSize(win, &w, &h);
	
	if(a.x < 0 || a.x >= w || a.y < 0 || a.y >= h)
		return glm::vec4(0.0, 0.0, 0.0, 1.0);
	
	GLenum fmt = GL_RGB;
	
	if(w) {
		if(!strcmp(f, "depth"))
			fmt = GL_DEPTH_COMPONENT;
		else if(!strcmp(f, "stencil"))
			fmt = GL_STENCIL_INDEX;
	}
	
	GLfloat c[3];
	
	glReadPixels(a.x, a.y, 1, 1, fmt, GL_FLOAT, c);
	
	return glm::vec4(c[0], c[1], c[2], 1.0);
}
```

##### Vessel (Window.v)
```javascript
pixel [a glm.ivec2, f String] {
	w Integer, h Integer
	
	glfw makeContextCurrent win
	glfw getWindowSize [win, w, h]
	
	(a.x < 0) | (a.x >= w) | (a.y < 0) | (a.y >= h) ?
		! glm.vec4 [0.0, 0.0, 0.0, 1.0]
	
	fmt: gl.RGB
	
	w ? (
		(strcmp [f, 'depth']) not ?
			fmt: gl.DEPTH_COMPONENT
		?? (strcmp [f, 'stencil']) not ?
			fmt: gl.STENCIL_INDEX
	)
	
	c GLfloat 3
	
	glReadPixels [a.x, a.y, 1, 1, fmt, gl.FLOAT, c]
	
	! glm.vec4 [c 0, c 1, c 2, 1.0]
}
```