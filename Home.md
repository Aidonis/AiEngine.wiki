#AiEngine BreakDown

##Initialize Framework
**Initialize(int screen_Width, int screen_Height, const char* window_Title)**  
Call this function to initialize the Framework

**FrameworkUpdate()**  
//Returns false when the window has been closed
//Use to keep game loop running

**ClearScreen()**  
//Clears the screen and sets to a default grey
//Use at the beginning of the game loop

##Sprite Work
**CreateSprite(const char*)**  
//Takes and XML doc that points to a sprite sheet
//Returns uint to a sprite texture ID

**SetSprite(uint, const char*)**  
//Takes uint for Sprite ID and a given Sprite Name matching an XML "Name"
//Sets the Texture ID to the new Sprite

**MoveSprite(uint, Vector2)**  
//Takes uint for Sprite ID and a Vector2 "Position"
//Sets the Sprites position to the given posiiton

**MoveSprite(uint, Float, Float)**  
//Takes uint for Sprite Id and an X, Y, float "Position"
//Sets the Sprites position to the given position

**DrawSprite(uint)**  
//Takes uint for Sprite ID
//Draws the Sprite at its current position

**LerpSprite(uint, vector2, float)**  
//Takes a Sprite ID, a new Vector2 position, and a float between 0-1
//Sets the Sprites position to a percent between its current position and the given one

##Input Handling
**IsKeyDown(int)**  
//Takes int refering to GLFW Key Value
//Returns true if key is down

**GetMouseLocation(double, double)**
//Takes two double value variables for X and Y
//Returns the mouse position to the given variables

**GetMouseButtonDown(int)**
//Takes int refering to GLFW mouse button value
//Returns true if mousebutton is down