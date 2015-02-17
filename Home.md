#AiEngine BreakDown

##Initialize Framework
**int Initialize(int screen_Width, int screen_Height, const char* window_Title)**  
Call this function to initialize the Framework

**bool FrameworkUpdate()**  
Call this function each frame to check that the framework is still running

**void ClearScreen()**  
Call this function to clear content that has been rendered on screen

##Sprite Work
**unsigned int CreateSprite(const char* sprite_XML)**  
Function to create a Sprite from XML and paired Sprite Sheet

**void SetSprite(unsigned int sprite_ID, const char* sprite_Name)**  
Function sets the sprite texture based on XML name

**void MoveSprite(unsigned int sprite_ID, float x_Pos, float y_Pos)**  
Function sets the position of the given Sprite ID

**void MoveSprite(unsigned int sprite_ID, vec2 xy_Position)**  
Function sets the position of the given Sprite ID

**void DrawSprite(unsigned int)**  
Function draws sprite at its current position

**void LerpSprite(unsigned int sprite_ID, vec2 xy_Pos, float a_Percent)**  
Function moves sprite to a position a percent between its current position and the given one

##Input Handling
**bool IsKeyDown(int)**  
Function returns true if the given key is pressed

**void GetMouseLocation(double& x_Pos, double& y_Pos)**  
Function sets the mouse position to the given xy values

**bool GetMouseButtonDown(int mouse_Button)**  
Function returns true if the given mouse button is down