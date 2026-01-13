# Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`namespace `[`eng`](#namespaceeng) |
`class `[`Game`](#classGame) | Main game application class.

# namespace `eng`

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public void `[`keyCallback`](#namespaceeng_1a438bb0bd0b7e8e672b707948817acfc9)`(GLFWwindow * window,int key,int,int action,int)`            |
`class `[`eng::Application`](#classeng_1_1Application) | Base class for game applications.
`class `[`eng::Engine`](#classeng_1_1Engine) | The core engine class managing the game lifecycle and systems.
`class `[`eng::GraphicsAPI`](#classeng_1_1GraphicsAPI) | Interface for interacting with the graphics hardware.
`class `[`eng::InputManager`](#classeng_1_1InputManager) | Manages keyboard input states.
`class `[`eng::Material`](#classeng_1_1Material) | Defines the visual properties of a surface.
`class `[`eng::Mesh`](#classeng_1_1Mesh) | Represents 3D geometry stored on the GPU.
`class `[`eng::RenderQueue`](#classeng_1_1RenderQueue) | Collects and executes render commands.
`class `[`eng::ShaderProgram`](#classeng_1_1ShaderProgram) | Represents a compiled and linked shader program on the GPU.
`struct `[`eng::RenderCommand`](#structeng_1_1RenderCommand) | Encapsulates all data needed to perform a single draw call.
`struct `[`eng::VertexElement`](#structeng_1_1VertexElement) | Describes a single attribute in a vertex (e.g., position, color).
`struct `[`eng::VertexLayout`](#structeng_1_1VertexLayout) | Describes the memory layout of a vertex.

## Members

#### `public void `[`keyCallback`](#namespaceeng_1a438bb0bd0b7e8e672b707948817acfc9)`(GLFWwindow * window,int key,int,int action,int)`

# class `eng::Application`

Base class for game applications.

Users should inherit from this class to create their game logic.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public virtual  `[`~Application`](#classeng_1_1Application_1acbaefb9d18ed1b55d72d3c2f708214d8)`() = default` |
`public bool `[`Init`](#classeng_1_1Application_1a9c04aae8e18a1c19ecf05cf2118a0bae)`()` | Initializes the application.
`public void `[`Update`](#classeng_1_1Application_1a2d1928186c33953bfcc137d1dbf49d13)`(float deltaTime)` | Updates the application state.
`public void `[`Destroy`](#classeng_1_1Application_1a9d838d4a474e6a852e52c8d9e4f61d10)`()` | Cleans up application resources.
`public void `[`SetNeedsToBeClosed`](#classeng_1_1Application_1aae1d31c7b47b366e1f3b2f54b96cc557)`(bool value)` | Sets whether the application should close.
`public bool `[`NeedsToBeClosed`](#classeng_1_1Application_1a7ef9a19c6498c26f0a137112ef22d3e4)`() const` | Checks if the application needs to be closed.

## Members

#### `public virtual  `[`~Application`](#classeng_1_1Application_1acbaefb9d18ed1b55d72d3c2f708214d8)`() = default`

#### `public bool `[`Init`](#classeng_1_1Application_1a9c04aae8e18a1c19ecf05cf2118a0bae)`()`

Initializes the application.

#### Returns

true if initialization was successful, false otherwise.

#### `public void `[`Update`](#classeng_1_1Application_1a2d1928186c33953bfcc137d1dbf49d13)`(float deltaTime)`

Updates the application state.

#### Parameters

*   `deltaTime` The time elapsed since the last frame in seconds.

#### `public void `[`Destroy`](#classeng_1_1Application_1a9d838d4a474e6a852e52c8d9e4f61d10)`()`

Cleans up application resources.

#### `public void `[`SetNeedsToBeClosed`](#classeng_1_1Application_1aae1d31c7b47b366e1f3b2f54b96cc557)`(bool value)`

Sets whether the application should close.

#### Parameters

*   `value` True if the application should close, false otherwise.

#### `public bool `[`NeedsToBeClosed`](#classeng_1_1Application_1a7ef9a19c6498c26f0a137112ef22d3e4)`() const`

Checks if the application needs to be closed.

#### Returns

True if the application should close, false otherwise.

# class `eng::Engine`

The core engine class managing the game lifecycle and systems.

This class follows the Singleton pattern and provides access to major engine systems like [GraphicsAPI](#classeng_1_1GraphicsAPI), [InputManager](#classeng_1_1InputManager), and [RenderQueue](#classeng_1_1RenderQueue).

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public bool `[`Init`](#classeng_1_1Engine_1a3ae444b0e5b7d0fd84f629b242388063)`(int width,int height)` | Initializes the engine and its systems.
`public void `[`Run`](#classeng_1_1Engine_1a4e686e8b52006a873a83ec842d374da3)`()` | Starts the main game loop.
`public void `[`Destroy`](#classeng_1_1Engine_1acb1a0c09b5f6cdfb0d080755191bad24)`()` | Shuts down the engine and cleans up resources.
`public void `[`SetApplication`](#classeng_1_1Engine_1a0d6656994a7631fba0d8d14851999f51)`(`[`Application`](#classeng_1_1Application)` * app)` | Sets the current application to be managed by the engine.
`public `[`Application`](#classeng_1_1Application)`*`[`GetApplication`](#classeng_1_1Engine_1a09591f6133073c8073d814360f0df16c)`()` | Gets the current application instance.
`public `[`InputManager`](#classeng_1_1InputManager)`&`[`GetInputManager`](#classeng_1_1Engine_1a4058d0dbee5a5b89c04d64d320dfa2fa)`()` | Gets the [InputManager](#classeng_1_1InputManager) system.
`public `[`GraphicsAPI`](#classeng_1_1GraphicsAPI)`&`[`GetGraphicsAPI`](#classeng_1_1Engine_1a1694550750471c44f7a14eb24d8ea572)`()` | Gets the [GraphicsAPI](#classeng_1_1GraphicsAPI) system.
`public `[`RenderQueue`](#classeng_1_1RenderQueue)`&`[`GetRenderQueue`](#classeng_1_1Engine_1ac3270b849e57a18ee40917a6013a4194)`()` | Gets the [RenderQueue](#classeng_1_1RenderQueue) system.

## Members

#### `public bool `[`Init`](#classeng_1_1Engine_1a3ae444b0e5b7d0fd84f629b242388063)`(int width,int height)`

Initializes the engine and its systems.

#### Parameters

*   `width` The width of the game window.

*   `height` The height of the game window.

#### Returns

true if initialization was successful, false otherwise.

#### `public void `[`Run`](#classeng_1_1Engine_1a4e686e8b52006a873a83ec842d374da3)`()`

Starts the main game loop.

#### `public void `[`Destroy`](#classeng_1_1Engine_1acb1a0c09b5f6cdfb0d080755191bad24)`()`

Shuts down the engine and cleans up resources.

#### `public void `[`SetApplication`](#classeng_1_1Engine_1a0d6656994a7631fba0d8d14851999f51)`(`[`Application`](#classeng_1_1Application)` * app)`

Sets the current application to be managed by the engine.

#### Parameters

*   `app` Pointer to the application instance.

#### `public `[`Application`](#classeng_1_1Application)`*`[`GetApplication`](#classeng_1_1Engine_1a09591f6133073c8073d814360f0df16c)`()`

Gets the current application instance.

#### Returns

Pointer to the [Application](#classeng_1_1Application) instance.

#### `public `[`InputManager`](#classeng_1_1InputManager)`&`[`GetInputManager`](#classeng_1_1Engine_1a4058d0dbee5a5b89c04d64d320dfa2fa)`()`

Gets the [InputManager](#classeng_1_1InputManager) system.

#### Returns

Reference to the [InputManager](#classeng_1_1InputManager).

#### `public `[`GraphicsAPI`](#classeng_1_1GraphicsAPI)`&`[`GetGraphicsAPI`](#classeng_1_1Engine_1a1694550750471c44f7a14eb24d8ea572)`()`

Gets the [GraphicsAPI](#classeng_1_1GraphicsAPI) system.

#### Returns

Reference to the [GraphicsAPI](#classeng_1_1GraphicsAPI).

#### `public `[`RenderQueue`](#classeng_1_1RenderQueue)`&`[`GetRenderQueue`](#classeng_1_1Engine_1ac3270b849e57a18ee40917a6013a4194)`()`

Gets the [RenderQueue](#classeng_1_1RenderQueue) system.

#### Returns

Reference to the [RenderQueue](#classeng_1_1RenderQueue).

# class `eng::GraphicsAPI`

Interface for interacting with the graphics hardware.

This class provides abstraction over OpenGL calls, allowing for resource creation, binding, and drawing.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public std::shared_ptr< `[`ShaderProgram`](#classeng_1_1ShaderProgram)`>`[`CreateShaderProgram`](#classeng_1_1GraphicsAPI_1ab373008933269efb8adf0fdba40eed7f)`(const std::string & vertexSource,const std::string & fragmentSource)` | Creates a shader program from vertex and fragment source.
`public GLuint `[`CreateVertexBuffer`](#classeng_1_1GraphicsAPI_1a9f6102b4a443648e4a9ce2f7176fe57a)`(const std::vector< float > & vertices)` | Creates a vertex buffer on the GPU.
`public GLuint `[`CreateIndexBuffer`](#classeng_1_1GraphicsAPI_1a726b7a99ed1a230c327d744eebea9887)`(const std::vector< uint32_t > & indices)` | Creates an index buffer on the GPU.
`public void `[`SetClearColor`](#classeng_1_1GraphicsAPI_1ab8b4064ce4eedb9f358b4713aa97f9db)`(float r,float g,float b,float a)` | Sets the clear color for the frame buffer.
`public void `[`ClearBuffers`](#classeng_1_1GraphicsAPI_1af6ecbf6f2cbf475c9752f85084336e3a)`()` | Clears the color and depth buffers.
`public void `[`BindShaderProgram`](#classeng_1_1GraphicsAPI_1af79fe25fe58b45245bf1f3c4f3eafa28)`(`[`ShaderProgram`](#classeng_1_1ShaderProgram)` * shaderProgram)` | Binds a shader program for use.
`public void `[`BindMaterial`](#classeng_1_1GraphicsAPI_1ab6c5f8ea0a7b5d8df015336cb4e80e67)`(`[`Material`](#classeng_1_1Material)` * material)` | Binds a material and its parameters for use.
`public void `[`BindMesh`](#classeng_1_1GraphicsAPI_1a4942dd42d96cc7719ce808c2c1bf4740)`(`[`Mesh`](#classeng_1_1Mesh)` * mesh)` | Binds a mesh's data for use.
`public void `[`DrawMesh`](#classeng_1_1GraphicsAPI_1a07f4daeab8620b94125fddcdcc27d209)`(`[`Mesh`](#classeng_1_1Mesh)` * mesh)` | Executes a draw call for a mesh.

## Members

#### `public std::shared_ptr< `[`ShaderProgram`](#classeng_1_1ShaderProgram)`>`[`CreateShaderProgram`](#classeng_1_1GraphicsAPI_1ab373008933269efb8adf0fdba40eed7f)`(const std::string & vertexSource,const std::string & fragmentSource)`

Creates a shader program from vertex and fragment source.

#### Parameters

*   `vertexSource` The source code for the vertex shader.

*   `fragmentSource` The source code for the fragment shader.

#### Returns

A shared pointer to the created [ShaderProgram](#classeng_1_1ShaderProgram).

#### `public GLuint `[`CreateVertexBuffer`](#classeng_1_1GraphicsAPI_1a9f6102b4a443648e4a9ce2f7176fe57a)`(const std::vector< float > & vertices)`

Creates a vertex buffer on the GPU.

#### Parameters

*   `vertices` The list of vertex data.

#### Returns

The OpenGL ID of the created buffer.

#### `public GLuint `[`CreateIndexBuffer`](#classeng_1_1GraphicsAPI_1a726b7a99ed1a230c327d744eebea9887)`(const std::vector< uint32_t > & indices)`

Creates an index buffer on the GPU.

#### Parameters

*   `indices` The list of index data.

#### Returns

The OpenGL ID of the created buffer.

#### `public void `[`SetClearColor`](#classeng_1_1GraphicsAPI_1ab8b4064ce4eedb9f358b4713aa97f9db)`(float r,float g,float b,float a)`

Sets the clear color for the frame buffer.

#### `public void `[`ClearBuffers`](#classeng_1_1GraphicsAPI_1af6ecbf6f2cbf475c9752f85084336e3a)`()`

Clears the color and depth buffers.

#### `public void `[`BindShaderProgram`](#classeng_1_1GraphicsAPI_1af79fe25fe58b45245bf1f3c4f3eafa28)`(`[`ShaderProgram`](#classeng_1_1ShaderProgram)` * shaderProgram)`

Binds a shader program for use.

#### Parameters

*   `shaderProgram` The shader program to bind.

#### `public void `[`BindMaterial`](#classeng_1_1GraphicsAPI_1ab6c5f8ea0a7b5d8df015336cb4e80e67)`(`[`Material`](#classeng_1_1Material)` * material)`

Binds a material and its parameters for use.

#### Parameters

*   `material` The material to bind.

#### `public void `[`BindMesh`](#classeng_1_1GraphicsAPI_1a4942dd42d96cc7719ce808c2c1bf4740)`(`[`Mesh`](#classeng_1_1Mesh)` * mesh)`

Binds a mesh's data for use.

#### Parameters

*   `mesh` The mesh to bind.

#### `public void `[`DrawMesh`](#classeng_1_1GraphicsAPI_1a07f4daeab8620b94125fddcdcc27d209)`(`[`Mesh`](#classeng_1_1Mesh)` * mesh)`

Executes a draw call for a mesh.

#### Parameters

*   `mesh` The mesh to draw.

# class `eng::InputManager`

Manages keyboard input states.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public void `[`SetKeyPressed`](#classeng_1_1InputManager_1aa2bd26f69b92f22852dab3624e4a6722)`(int key,bool pressed)` | Sets the state of a key.
`public bool `[`IsKeyPressed`](#classeng_1_1InputManager_1a4f189a35b5e1a961b04f57be0e81a787)`(int key)` | Checks if a key is currently pressed.

## Members

#### `public void `[`SetKeyPressed`](#classeng_1_1InputManager_1aa2bd26f69b92f22852dab3624e4a6722)`(int key,bool pressed)`

Sets the state of a key.

#### Parameters

*   `key` The key code.

*   `pressed` True if the key is pressed, false otherwise.

#### `public bool `[`IsKeyPressed`](#classeng_1_1InputManager_1a4f189a35b5e1a961b04f57be0e81a787)`(int key)`

Checks if a key is currently pressed.

#### Parameters

*   `key` The key code.

#### Returns

True if the key is pressed, false otherwise.

# class `eng::Material`

Defines the visual properties of a surface.

A material consists of a shader program and a set of parameters (uniforms) that are passed to the shader.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public void `[`SetShaderProgram`](#classeng_1_1Material_1a880479bccd53086eebccdaf73b830548)`(const std::shared_ptr< `[`ShaderProgram`](#classeng_1_1ShaderProgram)` > & shaderProgram)` | Sets the shader program used by this material.
`public void `[`SetParam`](#classeng_1_1Material_1a5881a2d2646453e09c72287be3ea83a3)`(const std::string & name,float value)` | Sets a float parameter for the material.
`public void `[`SetParam`](#classeng_1_1Material_1a39ab846a7781efbc5a64f598b9eeb9b3)`(const std::string & name,float v0,float v1)` | Sets a 2-component float parameter for the material.
`public void `[`Bind`](#classeng_1_1Material_1a258dbeaa1fdf72d495dfecd55a819d8f)`()` | Binds the material (shader and parameters) for rendering.

## Members

#### `public void `[`SetShaderProgram`](#classeng_1_1Material_1a880479bccd53086eebccdaf73b830548)`(const std::shared_ptr< `[`ShaderProgram`](#classeng_1_1ShaderProgram)` > & shaderProgram)`

Sets the shader program used by this material.

#### Parameters

*   `shaderProgram` A shared pointer to the [ShaderProgram](#classeng_1_1ShaderProgram).

#### `public void `[`SetParam`](#classeng_1_1Material_1a5881a2d2646453e09c72287be3ea83a3)`(const std::string & name,float value)`

Sets a float parameter for the material.

#### Parameters

*   `name` The name of the uniform in the shader.

*   `value` The value to set.

#### `public void `[`SetParam`](#classeng_1_1Material_1a39ab846a7781efbc5a64f598b9eeb9b3)`(const std::string & name,float v0,float v1)`

Sets a 2-component float parameter for the material.

#### Parameters

*   `name` The name of the uniform in the shader.

*   `v0` First component.

*   `v1` Second component.

#### `public void `[`Bind`](#classeng_1_1Material_1a258dbeaa1fdf72d495dfecd55a819d8f)`()`

Binds the material (shader and parameters) for rendering.

# class `eng::Mesh`

Represents 3D geometry stored on the GPU.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public  `[`Mesh`](#classeng_1_1Mesh_1a371ef52038cc08554f7fe14007b2d30d)`(const `[`VertexLayout`](#structeng_1_1VertexLayout)` & layout,const std::vector< float > & vertices,const std::vector< uint32_t > & indices)` | Constructs a mesh with vertex and index data.
`public  `[`Mesh`](#classeng_1_1Mesh_1a0ab8d78206e59153b0623a524c074620)`(const `[`VertexLayout`](#structeng_1_1VertexLayout)` & layout,const std::vector< float > & vertices)` | Constructs a mesh with only vertex data (for non-indexed rendering).
`public  `[`Mesh`](#classeng_1_1Mesh_1a20559e7a62d6116203b5aeeef192767a)`(const `[`Mesh`](#classeng_1_1Mesh)` &) = delete` |
`public `[`Mesh`](#classeng_1_1Mesh)`&`[`operator=`](#classeng_1_1Mesh_1a30f865d05a9d00bc79938baf655bdccf)`(const `[`Mesh`](#classeng_1_1Mesh)` &) = delete` |
`public void `[`Bind`](#classeng_1_1Mesh_1ab91beb19ad0cd3197c1a91cc84919bca)`()` | Binds the mesh buffers (VAO, VBO, EBO) for rendering.
`public void `[`Draw`](#classeng_1_1Mesh_1a32d1c1f432672be2f887517e0c1aa7b5)`()` | Executes the draw call for this mesh.

## Members

#### `public  `[`Mesh`](#classeng_1_1Mesh_1a371ef52038cc08554f7fe14007b2d30d)`(const `[`VertexLayout`](#structeng_1_1VertexLayout)` & layout,const std::vector< float > & vertices,const std::vector< uint32_t > & indices)`

Constructs a mesh with vertex and index data.

#### Parameters

*   `layout` The layout of the vertex data.

*   `vertices` The vertex data.

*   `indices` The index data.

#### `public  `[`Mesh`](#classeng_1_1Mesh_1a0ab8d78206e59153b0623a524c074620)`(const `[`VertexLayout`](#structeng_1_1VertexLayout)` & layout,const std::vector< float > & vertices)`

Constructs a mesh with only vertex data (for non-indexed rendering).

#### Parameters

*   `layout` The layout of the vertex data.

*   `vertices` The vertex data.

#### `public  `[`Mesh`](#classeng_1_1Mesh_1a20559e7a62d6116203b5aeeef192767a)`(const `[`Mesh`](#classeng_1_1Mesh)` &) = delete`

#### `public `[`Mesh`](#classeng_1_1Mesh)`&`[`operator=`](#classeng_1_1Mesh_1a30f865d05a9d00bc79938baf655bdccf)`(const `[`Mesh`](#classeng_1_1Mesh)` &) = delete`

#### `public void `[`Bind`](#classeng_1_1Mesh_1ab91beb19ad0cd3197c1a91cc84919bca)`()`

Binds the mesh buffers (VAO, VBO, EBO) for rendering.

#### `public void `[`Draw`](#classeng_1_1Mesh_1a32d1c1f432672be2f887517e0c1aa7b5)`()`

Executes the draw call for this mesh.

# class `eng::RenderQueue`

Collects and executes render commands.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public void `[`Submit`](#classeng_1_1RenderQueue_1ab8a31bf498f8f5931a034f025fcdfa0f)`(const `[`RenderCommand`](#structeng_1_1RenderCommand)` & command)` | Submits a command to the queue.
`public void `[`Draw`](#classeng_1_1RenderQueue_1a3f1b080d1b4f18534a99ad2dcfc5960b)`(`[`GraphicsAPI`](#classeng_1_1GraphicsAPI)` & graphicsAPI)` | Executes all submitted render commands.

## Members

#### `public void `[`Submit`](#classeng_1_1RenderQueue_1ab8a31bf498f8f5931a034f025fcdfa0f)`(const `[`RenderCommand`](#structeng_1_1RenderCommand)` & command)`

Submits a command to the queue.

#### Parameters

*   `command` The render command to add.

#### `public void `[`Draw`](#classeng_1_1RenderQueue_1a3f1b080d1b4f18534a99ad2dcfc5960b)`(`[`GraphicsAPI`](#classeng_1_1GraphicsAPI)` & graphicsAPI)`

Executes all submitted render commands.

#### Parameters

*   `graphicsAPI` The graphics API instance to use for drawing.

# class `eng::ShaderProgram`

Represents a compiled and linked shader program on the GPU.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public  `[`ShaderProgram`](#classeng_1_1ShaderProgram_1a790b2b263c45f253c36afaae120ec790)`() = delete` |
`public  `[`ShaderProgram`](#classeng_1_1ShaderProgram_1ab215a50910c09d48b31839ce5b08b91e)`(const `[`ShaderProgram`](#classeng_1_1ShaderProgram)` &) = delete` |
`public `[`ShaderProgram`](#classeng_1_1ShaderProgram)`&`[`operator=`](#classeng_1_1ShaderProgram_1abeffc609d5ff441723476f4886ee841c)`(const `[`ShaderProgram`](#classeng_1_1ShaderProgram)` &) = delete` |
`public  explicit `[`ShaderProgram`](#classeng_1_1ShaderProgram_1a76d7823a35b429831d5e307e05ef8b13)`(GLuint shaderProgramID)` | Constructs a [ShaderProgram](#classeng_1_1ShaderProgram) with an existing OpenGL shader program ID.
`public  `[`~ShaderProgram`](#classeng_1_1ShaderProgram_1af237e7ccbaff4a5bd5bc49b219c78b66)`()` | Destructor that deletes the shader program from the GPU.
`public void `[`Bind`](#classeng_1_1ShaderProgram_1a0e297cff2d7cd58418ed5612cdff0f64)`()` | Binds this shader program for use in the current rendering state.
`public GLint `[`GetUniformLocation`](#classeng_1_1ShaderProgram_1a255b9800814e1be08ef54cbe96247c39)`(const std::string & name)` | Retrieves the location of a uniform variable.
`public void `[`SetUniform`](#classeng_1_1ShaderProgram_1a8b57142aa8266162349a5846c4f6cb6c)`(const std::string & name,float value)` | Sets a float uniform value.
`public void `[`SetUniform`](#classeng_1_1ShaderProgram_1a8cf624d65d2545869fe75fc65de891ed)`(const std::string & name,float v0,float v1)` | Sets a 2-component float uniform value.

## Members

#### `public  `[`ShaderProgram`](#classeng_1_1ShaderProgram_1a790b2b263c45f253c36afaae120ec790)`() = delete`

#### `public  `[`ShaderProgram`](#classeng_1_1ShaderProgram_1ab215a50910c09d48b31839ce5b08b91e)`(const `[`ShaderProgram`](#classeng_1_1ShaderProgram)` &) = delete`

#### `public `[`ShaderProgram`](#classeng_1_1ShaderProgram)`&`[`operator=`](#classeng_1_1ShaderProgram_1abeffc609d5ff441723476f4886ee841c)`(const `[`ShaderProgram`](#classeng_1_1ShaderProgram)` &) = delete`

#### `public  explicit `[`ShaderProgram`](#classeng_1_1ShaderProgram_1a76d7823a35b429831d5e307e05ef8b13)`(GLuint shaderProgramID)`

Constructs a [ShaderProgram](#classeng_1_1ShaderProgram) with an existing OpenGL shader program ID.

#### Parameters

*   `shaderProgramID` The ID of the linked shader program.

#### `public  `[`~ShaderProgram`](#classeng_1_1ShaderProgram_1af237e7ccbaff4a5bd5bc49b219c78b66)`()`

Destructor that deletes the shader program from the GPU.

#### `public void `[`Bind`](#classeng_1_1ShaderProgram_1a0e297cff2d7cd58418ed5612cdff0f64)`()`

Binds this shader program for use in the current rendering state.

#### `public GLint `[`GetUniformLocation`](#classeng_1_1ShaderProgram_1a255b9800814e1be08ef54cbe96247c39)`(const std::string & name)`

Retrieves the location of a uniform variable.

#### Parameters

*   `name` The name of the uniform variable.

#### Returns

The location of the uniform, or -1 if not found.

#### `public void `[`SetUniform`](#classeng_1_1ShaderProgram_1a8b57142aa8266162349a5846c4f6cb6c)`(const std::string & name,float value)`

Sets a float uniform value.

#### Parameters

*   `name` The name of the uniform.

*   `value` The value to set.

#### `public void `[`SetUniform`](#classeng_1_1ShaderProgram_1a8cf624d65d2545869fe75fc65de891ed)`(const std::string & name,float v0,float v1)`

Sets a 2-component float uniform value.

#### Parameters

*   `name` The name of the uniform.

*   `v0` First component.

*   `v1` Second component.

# struct `eng::RenderCommand`

Encapsulates all data needed to perform a single draw call.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public `[`Mesh`](#classeng_1_1Mesh)`*`[`mesh`](#structeng_1_1RenderCommand_1ae8d86ac4e9ef011586f118655c01e7d1) | The geometry to draw.
`public `[`Material`](#classeng_1_1Material)`*`[`material`](#structeng_1_1RenderCommand_1a526aba5a0b5314d0504177c173ec6635) | The visual properties to use.

## Members

#### `public `[`Mesh`](#classeng_1_1Mesh)`*`[`mesh`](#structeng_1_1RenderCommand_1ae8d86ac4e9ef011586f118655c01e7d1)

The geometry to draw.

#### `public `[`Material`](#classeng_1_1Material)`*`[`material`](#structeng_1_1RenderCommand_1a526aba5a0b5314d0504177c173ec6635)

The visual properties to use.

# struct `eng::VertexElement`

Describes a single attribute in a vertex (e.g., position, color).

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public GLuint `[`index`](#structeng_1_1VertexElement_1aca9a8fc7092fd5692959c74b35b3f3a6) | Attribute location in the shader.
`public GLuint `[`size`](#structeng_1_1VertexElement_1a8cf30334ecfc9e276af83a8c6e6ab8da) | Number of components (e.g., 3 for RGB).
`public GLuint `[`type`](#structeng_1_1VertexElement_1abbe65ca6c70501d71ee37d87023f34d5) | Data type (e.g., GL\_FLOAT).
`public uint32_t `[`offset`](#structeng_1_1VertexElement_1aafea2af4c85a23c898d9c844e9caef69) | Byte offset from the start of the vertex.

## Members

#### `public GLuint `[`index`](#structeng_1_1VertexElement_1aca9a8fc7092fd5692959c74b35b3f3a6)

Attribute location in the shader.

#### `public GLuint `[`size`](#structeng_1_1VertexElement_1a8cf30334ecfc9e276af83a8c6e6ab8da)

Number of components (e.g., 3 for RGB).

#### `public GLuint `[`type`](#structeng_1_1VertexElement_1abbe65ca6c70501d71ee37d87023f34d5)

Data type (e.g., GL\_FLOAT).

#### `public uint32_t `[`offset`](#structeng_1_1VertexElement_1aafea2af4c85a23c898d9c844e9caef69)

Byte offset from the start of the vertex.

# struct `eng::VertexLayout`

Describes the memory layout of a vertex.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public std::vector< `[`VertexElement`](#structeng_1_1VertexElement)`>`[`elements`](#structeng_1_1VertexLayout_1afea25b32f1e48acdbe76e8b532965e55) | List of elements in the layout.
`public uint32_t `[`stride`](#structeng_1_1VertexLayout_1ac50083f38e9a0be7821563e2a1791471) | Total size of a single vertex in bytes.

## Members

#### `public std::vector< `[`VertexElement`](#structeng_1_1VertexElement)`>`[`elements`](#structeng_1_1VertexLayout_1afea25b32f1e48acdbe76e8b532965e55)

List of elements in the layout.

#### `public uint32_t `[`stride`](#structeng_1_1VertexLayout_1ac50083f38e9a0be7821563e2a1791471)

Total size of a single vertex in bytes.

# class `Game`

    class Game
      : public eng::Application

Main game application class.

This class handles the lifecycle of the game, including initialization, updates, and destruction.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public virtual bool `[`Init`](#classGame_1afd8da196dc85f62b8a7952fe634a1720)`()` | Initializes the game.
`public virtual void `[`Update`](#classGame_1a8bcf6c2af098a041d84581f94f0b9b88)`(float deltaTime)` | Updates the game state.
`public virtual void `[`Destroy`](#classGame_1a3412fd18c84dec3f0b7d29d1b9f86632)`()` | Cleans up game resources.

## Members

#### `public virtual bool `[`Init`](#classGame_1afd8da196dc85f62b8a7952fe634a1720)`()`

Initializes the game.

#### Returns

true if initialization was successful, false otherwise.

#### `public virtual void `[`Update`](#classGame_1a8bcf6c2af098a041d84581f94f0b9b88)`(float deltaTime)`

Updates the game state.

#### Parameters

*   `deltaTime` The time elapsed since the last frame.

#### `public virtual void `[`Destroy`](#classGame_1a3412fd18c84dec3f0b7d29d1b9f86632)`()`

Cleans up game resources.

Generated by [Moxygen](https://sourcey.com/moxygen)
