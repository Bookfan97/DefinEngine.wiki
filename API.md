# Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`namespace `[`eng`](#namespaceeng) |
`class `[`Game`](#classGame) | The main game class which inherits from the engine's Application class.
`class `[`TestObject`](#classTestObject) | A sample game object used for testing engine functionality.

# namespace `eng`

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public void `[`keyCallback`](#namespaceeng_1a438bb0bd0b7e8e672b707948817acfc9)`(GLFWwindow * window,int key,int,int action,int)`            |
`public void `[`mouseButtonCallback`](#namespaceeng_1a51b28e3c8499342607b1a34a644c5f9e)`(GLFWwindow * window,int button,int action,int)`            |
`public void `[`cursorPositionCallback`](#namespaceeng_1a903383b1ba6c68053c7651d5d43032fc)`(GLFWwindow * window,double xpos,double ypos)`            |
`class `[`eng::Application`](#classeng_1_1Application) | Base class for all engine-based applications.
`class `[`eng::CameraComponent`](#classeng_1_1CameraComponent) | [Component](#classeng_1_1Component) that provides camera functionality to a game object.
`class `[`eng::Component`](#classeng_1_1Component) | Base class for all components that can be attached to game objects.
`class `[`eng::Engine`](#classeng_1_1Engine) | The core engine class managing subsystems and the application lifecycle.
`class `[`eng::GameObject`](#classeng_1_1GameObject) | Base class for all entities in the game world.
`class `[`eng::GraphicsAPI`](#classeng_1_1GraphicsAPI) | Interface for graphics operations and resource management.
`class `[`eng::InputManager`](#classeng_1_1InputManager) | Manages keyboard and mouse input states.
`class `[`eng::Material`](#classeng_1_1Material) | Represents a surface's visual properties, including shader and parameters.
`class `[`eng::Mesh`](#classeng_1_1Mesh) | Represents a 3D geometry consisting of vertices and optional indices.
`class `[`eng::MeshComponent`](#classeng_1_1MeshComponent) | [Component](#classeng_1_1Component) that encapsulates a mesh and a material for rendering.
`class `[`eng::PlayerControllerComponent`](#classeng_1_1PlayerControllerComponent) | [Component](#classeng_1_1Component) that provides player-controlled movement and rotation.
`class `[`eng::RenderQueue`](#classeng_1_1RenderQueue) | Collects render commands and executes them in order.
`class `[`eng::Scene`](#classeng_1_1Scene) | Manages a collection of game objects and the active camera.
`class `[`eng::ShaderProgram`](#classeng_1_1ShaderProgram) | Manages an OpenGL shader program, including uniforms and binding.
`struct `[`eng::CameraData`](#structeng_1_1CameraData) | Contains view and projection matrices for rendering.
`struct `[`eng::RenderCommand`](#structeng_1_1RenderCommand) | A command containing all information needed to draw an object.
`struct `[`eng::VertexElement`](#structeng_1_1VertexElement) | Describes a single element of a vertex (e.g., position, color).
`struct `[`eng::VertexLayout`](#structeng_1_1VertexLayout) | Describes the layout of a full vertex in a buffer.

## Members

#### `public void `[`keyCallback`](#namespaceeng_1a438bb0bd0b7e8e672b707948817acfc9)`(GLFWwindow * window,int key,int,int action,int)`

#### `public void `[`mouseButtonCallback`](#namespaceeng_1a51b28e3c8499342607b1a34a644c5f9e)`(GLFWwindow * window,int button,int action,int)`

#### `public void `[`cursorPositionCallback`](#namespaceeng_1a903383b1ba6c68053c7651d5d43032fc)`(GLFWwindow * window,double xpos,double ypos)`

# class `eng::Application`

Base class for all engine-based applications.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public virtual  `[`~Application`](#classeng_1_1Application_1acbaefb9d18ed1b55d72d3c2f708214d8)`() = default` | Virtual destructor.
`public bool `[`Init`](#classeng_1_1Application_1a9c04aae8e18a1c19ecf05cf2118a0bae)`()` | Pure virtual function for application initialization.
`public void `[`Update`](#classeng_1_1Application_1a2d1928186c33953bfcc137d1dbf49d13)`(float deltaTime)` | Pure virtual function for the application update loop.
`public void `[`Destroy`](#classeng_1_1Application_1a9d838d4a474e6a852e52c8d9e4f61d10)`()` | Pure virtual function for application cleanup.
`public void `[`SetNeedsToBeClosed`](#classeng_1_1Application_1aae1d31c7b47b366e1f3b2f54b96cc557)`(bool value)` | Sets whether the application should close.
`public bool `[`NeedsToBeClosed`](#classeng_1_1Application_1a7ef9a19c6498c26f0a137112ef22d3e4)`() const` | Checks if the application has been requested to close.

## Members

#### `public virtual  `[`~Application`](#classeng_1_1Application_1acbaefb9d18ed1b55d72d3c2f708214d8)`() = default`

Virtual destructor.

#### `public bool `[`Init`](#classeng_1_1Application_1a9c04aae8e18a1c19ecf05cf2118a0bae)`()`

Pure virtual function for application initialization.

#### Returns

true if initialization was successful, false otherwise.

#### `public void `[`Update`](#classeng_1_1Application_1a2d1928186c33953bfcc137d1dbf49d13)`(float deltaTime)`

Pure virtual function for the application update loop.

#### Parameters

*   `deltaTime` The time since the last frame in seconds.

#### `public void `[`Destroy`](#classeng_1_1Application_1a9d838d4a474e6a852e52c8d9e4f61d10)`()`

Pure virtual function for application cleanup.

#### `public void `[`SetNeedsToBeClosed`](#classeng_1_1Application_1aae1d31c7b47b366e1f3b2f54b96cc557)`(bool value)`

Sets whether the application should close.

#### Parameters

*   `value` true to request closing, false otherwise.

#### `public bool `[`NeedsToBeClosed`](#classeng_1_1Application_1a7ef9a19c6498c26f0a137112ef22d3e4)`() const`

Checks if the application has been requested to close.

#### Returns

true if closing is requested, false otherwise.

# class `eng::CameraComponent`

    class eng::CameraComponent
      : public eng::Component

[Component](#classeng_1_1Component) that provides camera functionality to a game object.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public virtual `[`void`](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968)` `[`Update`](#classeng_1_1CameraComponent_1a52bca6f65780efbdb2b9b3902e8471fb)`(`[`float`](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968)` deltaTime)` | Updates the camera component.
`public glm::mat4 `[`GetViewMatrix`](#classeng_1_1CameraComponent_1a44c5a2efc46e4c40d5c8f775d51c1b75)`() const` | Calculates the view matrix based on the object's transform.
`public glm::mat4 `[`GetProjectionMatrix`](#classeng_1_1CameraComponent_1a39bcfb8ce405f46d1224aab8a920cce9)`(`[`float`](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968)` aspect) const` | Calculates the projection matrix.

## Members

#### `public virtual `[`void`](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968)` `[`Update`](#classeng_1_1CameraComponent_1a52bca6f65780efbdb2b9b3902e8471fb)`(`[`float`](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968)` deltaTime)`

Updates the camera component.

#### Parameters

*   `deltaTime` The time since the last frame in seconds.

#### `public glm::mat4 `[`GetViewMatrix`](#classeng_1_1CameraComponent_1a44c5a2efc46e4c40d5c8f775d51c1b75)`() const`

Calculates the view matrix based on the object's transform.

#### Returns

The 4x4 view matrix.

#### `public glm::mat4 `[`GetProjectionMatrix`](#classeng_1_1CameraComponent_1a39bcfb8ce405f46d1224aab8a920cce9)`(`[`float`](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968)` aspect) const`

Calculates the projection matrix.

#### Parameters

*   `aspect` The aspect ratio of the viewport.

#### Returns

The 4x4 projection matrix.

# class `eng::Component`

Base class for all components that can be attached to game objects.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public virtual  `[`~Component`](#classeng_1_1Component_1a83f2ef6c792e18c77d33fb1ec94bd049)`() = default` | Virtual destructor.
`public `[`void`](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968)` `[`Update`](#classeng_1_1Component_1a77b53414006afe8d7e5a8deeedbcdc76)`(`[`float`](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968)` deltaTime)` | Pure virtual function for the component's update logic.
`public `[`size_t`](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968)` `[`GetTypeId`](#classeng_1_1Component_1ae5c176fd057b9062cfb486dd4ba07eb8)`() const` | Gets the type ID of the component.
`public `[`GameObject`](#classeng_1_1GameObject)`*`[`GetOwner`](#classeng_1_1Component_1a7adfc3acdbc804cb565a94cbc71a7f09)`()` | Gets the owner game object.
`protected `[`GameObject`](#classeng_1_1GameObject)`*`[`m_owner`](#classeng_1_1Component_1af9b0d3590ca2c5398061a328e42f6812) | Pointer to the owning game object.

## Members

#### `public virtual  `[`~Component`](#classeng_1_1Component_1a83f2ef6c792e18c77d33fb1ec94bd049)`() = default`

Virtual destructor.

#### `public `[`void`](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968)` `[`Update`](#classeng_1_1Component_1a77b53414006afe8d7e5a8deeedbcdc76)`(`[`float`](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968)` deltaTime)`

Pure virtual function for the component's update logic.

#### Parameters

*   `deltaTime` The time since the last frame in seconds.

#### `public `[`size_t`](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968)` `[`GetTypeId`](#classeng_1_1Component_1ae5c176fd057b9062cfb486dd4ba07eb8)`() const`

Gets the type ID of the component.

#### Returns

The unique type ID.

#### `public `[`GameObject`](#classeng_1_1GameObject)`*`[`GetOwner`](#classeng_1_1Component_1a7adfc3acdbc804cb565a94cbc71a7f09)`()`

Gets the owner game object.

#### Returns

Pointer to the owning [GameObject](#classeng_1_1GameObject).

#### `protected `[`GameObject`](#classeng_1_1GameObject)`*`[`m_owner`](#classeng_1_1Component_1af9b0d3590ca2c5398061a328e42f6812)

Pointer to the owning game object.

# class `eng::Engine`

The core engine class managing subsystems and the application lifecycle.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public  `[`Engine`](#classeng_1_1Engine_1a5e3be703bc116ba52f4e8cc729693858)`(const `[`Engine`](#classeng_1_1Engine)` &) = delete` |
`public  `[`Engine`](#classeng_1_1Engine_1a59b2321d122c4c395ce1bffda4e4c193)`(`[`Engine`](#classeng_1_1Engine)` &&) = delete` |
`public `[`Engine`](#classeng_1_1Engine)`&`[`operator=`](#classeng_1_1Engine_1ab19888f2fe839d786fcf9b92c4034df8)`(const `[`Engine`](#classeng_1_1Engine)` &) = delete` |
`public `[`Engine`](#classeng_1_1Engine)`&`[`operator=`](#classeng_1_1Engine_1ab535770b6b33360527648efbfe815cf8)`(`[`Engine`](#classeng_1_1Engine)` &&) = delete` |
`public bool `[`Init`](#classeng_1_1Engine_1a3ae444b0e5b7d0fd84f629b242388063)`(int width,int height)` | Initializes the engine and its subsystems.
`public void `[`Run`](#classeng_1_1Engine_1a4e686e8b52006a873a83ec842d374da3)`()` | Runs the main engine loop.
`public void `[`Destroy`](#classeng_1_1Engine_1acb1a0c09b5f6cdfb0d080755191bad24)`()` | Shuts down the engine and cleans up resources.
`public void `[`SetApplication`](#classeng_1_1Engine_1a0d6656994a7631fba0d8d14851999f51)`(`[`Application`](#classeng_1_1Application)` * app)` | Sets the current application.
`public `[`Application`](#classeng_1_1Application)`*`[`GetApplication`](#classeng_1_1Engine_1a09591f6133073c8073d814360f0df16c)`()` | Gets the current application.
`public `[`InputManager`](#classeng_1_1InputManager)`&`[`GetInputManager`](#classeng_1_1Engine_1a4058d0dbee5a5b89c04d64d320dfa2fa)`()` | Gets the input manager.
`public `[`GraphicsAPI`](#classeng_1_1GraphicsAPI)`&`[`GetGraphicsAPI`](#classeng_1_1Engine_1a1694550750471c44f7a14eb24d8ea572)`()` | Gets the graphics API interface.
`public `[`RenderQueue`](#classeng_1_1RenderQueue)`&`[`GetRenderQueue`](#classeng_1_1Engine_1ac3270b849e57a18ee40917a6013a4194)`()` | Gets the render queue.
`public void `[`SetScene`](#classeng_1_1Engine_1a6e9d89af79024e2e3587e1051987d499)`(std::unique_ptr< `[`Scene`](#classeng_1_1Scene)` > scene)` | Sets the current scene.
`public `[`Scene`](#classeng_1_1Scene)`*`[`GetScene`](#classeng_1_1Engine_1a09980442e9043a367ca8a2c0df65db70)`()` | Gets the current scene.

## Members

#### `public  `[`Engine`](#classeng_1_1Engine_1a5e3be703bc116ba52f4e8cc729693858)`(const `[`Engine`](#classeng_1_1Engine)` &) = delete`

#### `public  `[`Engine`](#classeng_1_1Engine_1a59b2321d122c4c395ce1bffda4e4c193)`(`[`Engine`](#classeng_1_1Engine)` &&) = delete`

#### `public `[`Engine`](#classeng_1_1Engine)`&`[`operator=`](#classeng_1_1Engine_1ab19888f2fe839d786fcf9b92c4034df8)`(const `[`Engine`](#classeng_1_1Engine)` &) = delete`

#### `public `[`Engine`](#classeng_1_1Engine)`&`[`operator=`](#classeng_1_1Engine_1ab535770b6b33360527648efbfe815cf8)`(`[`Engine`](#classeng_1_1Engine)` &&) = delete`

#### `public bool `[`Init`](#classeng_1_1Engine_1a3ae444b0e5b7d0fd84f629b242388063)`(int width,int height)`

Initializes the engine and its subsystems.

#### Parameters

*   `width` The width of the game window.

*   `height` The height of the game window.

#### Returns

true if initialization was successful, false otherwise.

#### `public void `[`Run`](#classeng_1_1Engine_1a4e686e8b52006a873a83ec842d374da3)`()`

Runs the main engine loop.

#### `public void `[`Destroy`](#classeng_1_1Engine_1acb1a0c09b5f6cdfb0d080755191bad24)`()`

Shuts down the engine and cleans up resources.

#### `public void `[`SetApplication`](#classeng_1_1Engine_1a0d6656994a7631fba0d8d14851999f51)`(`[`Application`](#classeng_1_1Application)` * app)`

Sets the current application.

#### Parameters

*   `app` Pointer to the application.

#### `public `[`Application`](#classeng_1_1Application)`*`[`GetApplication`](#classeng_1_1Engine_1a09591f6133073c8073d814360f0df16c)`()`

Gets the current application.

#### Returns

Pointer to the current application.

#### `public `[`InputManager`](#classeng_1_1InputManager)`&`[`GetInputManager`](#classeng_1_1Engine_1a4058d0dbee5a5b89c04d64d320dfa2fa)`()`

Gets the input manager.

#### Returns

Reference to the input manager.

#### `public `[`GraphicsAPI`](#classeng_1_1GraphicsAPI)`&`[`GetGraphicsAPI`](#classeng_1_1Engine_1a1694550750471c44f7a14eb24d8ea572)`()`

Gets the graphics API interface.

#### Returns

Reference to the graphics API.

#### `public `[`RenderQueue`](#classeng_1_1RenderQueue)`&`[`GetRenderQueue`](#classeng_1_1Engine_1ac3270b849e57a18ee40917a6013a4194)`()`

Gets the render queue.

#### Returns

Reference to the render queue.

#### `public void `[`SetScene`](#classeng_1_1Engine_1a6e9d89af79024e2e3587e1051987d499)`(std::unique_ptr< `[`Scene`](#classeng_1_1Scene)` > scene)`

Sets the current scene.

#### Parameters

*   `scene` Pointer to the scene.

#### `public `[`Scene`](#classeng_1_1Scene)`*`[`GetScene`](#classeng_1_1Engine_1a09980442e9043a367ca8a2c0df65db70)`()`

Gets the current scene.

#### Returns

Pointer to the current scene.

# class `eng::GameObject`

Base class for all entities in the game world.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public virtual  `[`~GameObject`](#classeng_1_1GameObject_1a2ac673f43dd97ae17665784525298ec2)`() = default` | Virtual destructor.
`public virtual void `[`Update`](#classeng_1_1GameObject_1a090f0dc229ddb3a4da0e18310aa9ef49)`(float deltaTime)` | Updates the game object and its components.
`public const std::string & `[`GetName`](#classeng_1_1GameObject_1a24431a6df674aa06c083d7655900d2b9)`() const` | Gets the name of the game object.
`public void `[`SetName`](#classeng_1_1GameObject_1a99c932aa64013d6d321f02cab7626e5d)`(const std::string & name)` | Sets the name of the game object.
`public `[`GameObject`](#classeng_1_1GameObject)`*`[`GetParent`](#classeng_1_1GameObject_1ac7e1cc9471600b94fa3898eb575992be)`()` | Gets the parent game object.
`public bool `[`IsAlive`](#classeng_1_1GameObject_1a8b900ef9d89937fca279d122722f7bed)`() const` | Checks if the object is still alive (not marked for destruction).
`public void `[`MarkForDestroy`](#classeng_1_1GameObject_1a3e299842239d1555fae4685f07d51f2e)`()` | Marks the object for destruction at the end of the frame.
`public void `[`AddComponent`](#classeng_1_1GameObject_1a8acc9fd93b847559b2da960455e42507)`(`[`Component`](#classeng_1_1Component)` * component)` | Adds a component to the game object.
`public template<>`  <br/>`inline T * `[`GetComponent`](#classeng_1_1GameObject_1a18636049d7b8653b52d84bbfa3f438a7)`()` | Gets a component of a specific type.
`public const glm::vec3 & `[`GetPosition`](#classeng_1_1GameObject_1a8ed580779a58f602688375befe33d7b9)`() const` | Gets the local position of the object.
`public void `[`SetPosition`](#classeng_1_1GameObject_1a78685a60d85d8255a761e398dd337a4b)`(const glm::vec3 & pos)` | Sets the local position of the object.
`public const glm::quat & `[`GetRotation`](#classeng_1_1GameObject_1a0f205aefae985dd0fee1fb0bd8bb6f44)`() const` | Gets the local rotation of the object.
`public void `[`SetRotation`](#classeng_1_1GameObject_1ada748e6eb08af780b2ecd1da56ad7aec)`(const glm::quat & rot)` | Sets the local rotation of the object.
`public const glm::vec3 & `[`GetScale`](#classeng_1_1GameObject_1a9b7fe037e3716a721d151a54d6044fc1)`() const` | Gets the local scale of the object.
`public void `[`SetScale`](#classeng_1_1GameObject_1a7dcbe818bb966638e7e803e436816786)`(const glm::vec3 & scale)` | Sets the local scale of the object.
`public glm::mat4 `[`GetLocalTransform`](#classeng_1_1GameObject_1a36261d3b3af3c26ad3fb17827317b6d4)`() const` | Calculates the local transformation matrix.
`public glm::mat4 `[`GetWorldTransform`](#classeng_1_1GameObject_1ad274148cc909628d2c06a179ab43f858)`() const` | Calculates the world transformation matrix.
`protected  `[`GameObject`](#classeng_1_1GameObject_1a1834fc381ae2e6473dd39ed4ed3665e1)`() = default` |

## Members

#### `public virtual  `[`~GameObject`](#classeng_1_1GameObject_1a2ac673f43dd97ae17665784525298ec2)`() = default`

Virtual destructor.

#### `public virtual void `[`Update`](#classeng_1_1GameObject_1a090f0dc229ddb3a4da0e18310aa9ef49)`(float deltaTime)`

Updates the game object and its components.

#### Parameters

*   `deltaTime` The time since the last frame in seconds.

#### `public const std::string & `[`GetName`](#classeng_1_1GameObject_1a24431a6df674aa06c083d7655900d2b9)`() const`

Gets the name of the game object.

#### Returns

The name string.

#### `public void `[`SetName`](#classeng_1_1GameObject_1a99c932aa64013d6d321f02cab7626e5d)`(const std::string & name)`

Sets the name of the game object.

#### Parameters

*   `name` The new name string.

#### `public `[`GameObject`](#classeng_1_1GameObject)`*`[`GetParent`](#classeng_1_1GameObject_1ac7e1cc9471600b94fa3898eb575992be)`()`

Gets the parent game object.

#### Returns

Pointer to the parent [GameObject](#classeng_1_1GameObject), or nullptr if none.

#### `public bool `[`IsAlive`](#classeng_1_1GameObject_1a8b900ef9d89937fca279d122722f7bed)`() const`

Checks if the object is still alive (not marked for destruction).

#### Returns

true if alive, false otherwise.

#### `public void `[`MarkForDestroy`](#classeng_1_1GameObject_1a3e299842239d1555fae4685f07d51f2e)`()`

Marks the object for destruction at the end of the frame.

#### `public void `[`AddComponent`](#classeng_1_1GameObject_1a8acc9fd93b847559b2da960455e42507)`(`[`Component`](#classeng_1_1Component)` * component)`

Adds a component to the game object.

#### Parameters

*   `component` Pointer to the component to add.

#### `public template<>`  <br/>`inline T * `[`GetComponent`](#classeng_1_1GameObject_1a18636049d7b8653b52d84bbfa3f438a7)`()`

Gets a component of a specific type.

#### Parameters

*   `T` The type of the component.

#### Returns

Pointer to the component if found, nullptr otherwise.

#### `public const glm::vec3 & `[`GetPosition`](#classeng_1_1GameObject_1a8ed580779a58f602688375befe33d7b9)`() const`

Gets the local position of the object.

#### Returns

Reference to the position vector.

#### `public void `[`SetPosition`](#classeng_1_1GameObject_1a78685a60d85d8255a761e398dd337a4b)`(const glm::vec3 & pos)`

Sets the local position of the object.

#### Parameters

*   `pos` The new position vector.

#### `public const glm::quat & `[`GetRotation`](#classeng_1_1GameObject_1a0f205aefae985dd0fee1fb0bd8bb6f44)`() const`

Gets the local rotation of the object.

#### Returns

Reference to the rotation quaternion.

#### `public void `[`SetRotation`](#classeng_1_1GameObject_1ada748e6eb08af780b2ecd1da56ad7aec)`(const glm::quat & rot)`

Sets the local rotation of the object.

#### Parameters

*   `rot` The new rotation quaternion.

#### `public const glm::vec3 & `[`GetScale`](#classeng_1_1GameObject_1a9b7fe037e3716a721d151a54d6044fc1)`() const`

Gets the local scale of the object.

#### Returns

Reference to the scale vector.

#### `public void `[`SetScale`](#classeng_1_1GameObject_1a7dcbe818bb966638e7e803e436816786)`(const glm::vec3 & scale)`

Sets the local scale of the object.

#### Parameters

*   `scale` The new scale vector.

#### `public glm::mat4 `[`GetLocalTransform`](#classeng_1_1GameObject_1a36261d3b3af3c26ad3fb17827317b6d4)`() const`

Calculates the local transformation matrix.

#### Returns

The 4x4 local transform matrix.

#### `public glm::mat4 `[`GetWorldTransform`](#classeng_1_1GameObject_1ad274148cc909628d2c06a179ab43f858)`() const`

Calculates the world transformation matrix.

#### Returns

The 4x4 world transform matrix.

#### `protected  `[`GameObject`](#classeng_1_1GameObject_1a1834fc381ae2e6473dd39ed4ed3665e1)`() = default`

# class `eng::GraphicsAPI`

Interface for graphics operations and resource management.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public void `[`Init`](#classeng_1_1GraphicsAPI_1a5a48c106873fc100b45a9adc43653e07)`()` | Initializes the graphics API (e.g., GLEW).
`public std::shared_ptr< `[`ShaderProgram`](#classeng_1_1ShaderProgram)`>`[`CreateShaderProgram`](#classeng_1_1GraphicsAPI_1ab373008933269efb8adf0fdba40eed7f)`(const std::string & vertexSource,const std::string & fragmentSource)` | Creates a shader program from vertex and fragment shader sources.
`public GLuint `[`CreateVertexBuffer`](#classeng_1_1GraphicsAPI_1a9f6102b4a443648e4a9ce2f7176fe57a)`(const std::vector< float > & vertices)` | Creates a vertex buffer on the GPU.
`public GLuint `[`CreateIndexBuffer`](#classeng_1_1GraphicsAPI_1a726b7a99ed1a230c327d744eebea9887)`(const std::vector< uint32_t > & indices)` | Creates an index buffer on the GPU.
`public void `[`SetClearColor`](#classeng_1_1GraphicsAPI_1ab8b4064ce4eedb9f358b4713aa97f9db)`(float r,float g,float b,float a)` | Sets the clear color for the frame buffers.
`public void `[`ClearBuffers`](#classeng_1_1GraphicsAPI_1af6ecbf6f2cbf475c9752f85084336e3a)`()` | Clears the color and depth buffers.
`public void `[`BindShaderProgram`](#classeng_1_1GraphicsAPI_1af79fe25fe58b45245bf1f3c4f3eafa28)`(`[`ShaderProgram`](#classeng_1_1ShaderProgram)` * shaderProgram)` | Binds a shader program for use in rendering.
`public void `[`BindMaterial`](#classeng_1_1GraphicsAPI_1ab6c5f8ea0a7b5d8df015336cb4e80e67)`(`[`Material`](#classeng_1_1Material)` * material)` | Binds a material for use in rendering.
`public void `[`BindMesh`](#classeng_1_1GraphicsAPI_1a4942dd42d96cc7719ce808c2c1bf4740)`(`[`Mesh`](#classeng_1_1Mesh)` * mesh)` | Binds a mesh's buffers and layout for rendering.
`public void `[`DrawMesh`](#classeng_1_1GraphicsAPI_1a07f4daeab8620b94125fddcdcc27d209)`(`[`Mesh`](#classeng_1_1Mesh)` * mesh)` | Draws a mesh using its index buffer.

## Members

#### `public void `[`Init`](#classeng_1_1GraphicsAPI_1a5a48c106873fc100b45a9adc43653e07)`()`

Initializes the graphics API (e.g., GLEW).

#### `public std::shared_ptr< `[`ShaderProgram`](#classeng_1_1ShaderProgram)`>`[`CreateShaderProgram`](#classeng_1_1GraphicsAPI_1ab373008933269efb8adf0fdba40eed7f)`(const std::string & vertexSource,const std::string & fragmentSource)`

Creates a shader program from vertex and fragment shader sources.

#### Parameters

*   `vertexSource` The source code of the vertex shader.

*   `fragmentSource` The source code of the fragment shader.

#### Returns

A shared pointer to the created [ShaderProgram](#classeng_1_1ShaderProgram).

#### `public GLuint `[`CreateVertexBuffer`](#classeng_1_1GraphicsAPI_1a9f6102b4a443648e4a9ce2f7176fe57a)`(const std::vector< float > & vertices)`

Creates a vertex buffer on the GPU.

#### Parameters

*   `vertices` The vertex data.

#### Returns

The OpenGL ID of the created vertex buffer.

#### `public GLuint `[`CreateIndexBuffer`](#classeng_1_1GraphicsAPI_1a726b7a99ed1a230c327d744eebea9887)`(const std::vector< uint32_t > & indices)`

Creates an index buffer on the GPU.

#### Parameters

*   `indices` The index data.

#### Returns

The OpenGL ID of the created index buffer.

#### `public void `[`SetClearColor`](#classeng_1_1GraphicsAPI_1ab8b4064ce4eedb9f358b4713aa97f9db)`(float r,float g,float b,float a)`

Sets the clear color for the frame buffers.

#### Parameters

*   `r` Red component (0.0 to 1.0).

*   `g` Green component (0.0 to 1.0).

*   `b` Blue component (0.0 to 1.0).

*   `a` Alpha component (0.0 to 1.0).

#### `public void `[`ClearBuffers`](#classeng_1_1GraphicsAPI_1af6ecbf6f2cbf475c9752f85084336e3a)`()`

Clears the color and depth buffers.

#### `public void `[`BindShaderProgram`](#classeng_1_1GraphicsAPI_1af79fe25fe58b45245bf1f3c4f3eafa28)`(`[`ShaderProgram`](#classeng_1_1ShaderProgram)` * shaderProgram)`

Binds a shader program for use in rendering.

#### Parameters

*   `shaderProgram` Pointer to the shader program to bind.

#### `public void `[`BindMaterial`](#classeng_1_1GraphicsAPI_1ab6c5f8ea0a7b5d8df015336cb4e80e67)`(`[`Material`](#classeng_1_1Material)` * material)`

Binds a material for use in rendering.

#### Parameters

*   `material` Pointer to the material to bind.

#### `public void `[`BindMesh`](#classeng_1_1GraphicsAPI_1a4942dd42d96cc7719ce808c2c1bf4740)`(`[`Mesh`](#classeng_1_1Mesh)` * mesh)`

Binds a mesh's buffers and layout for rendering.

#### Parameters

*   `mesh` Pointer to the mesh to bind.

#### `public void `[`DrawMesh`](#classeng_1_1GraphicsAPI_1a07f4daeab8620b94125fddcdcc27d209)`(`[`Mesh`](#classeng_1_1Mesh)` * mesh)`

Draws a mesh using its index buffer.

#### Parameters

*   `mesh` Pointer to the mesh to draw.

# class `eng::InputManager`

Manages keyboard and mouse input states.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public  `[`InputManager`](#classeng_1_1InputManager_1a44581c08b2496bfc61497e6cb18a12e7)`() = default` |
`public  `[`InputManager`](#classeng_1_1InputManager_1ae13f4a9785ced5e8304401ebbd67850d)`(const `[`InputManager`](#classeng_1_1InputManager)` &) = delete` |
`public  `[`InputManager`](#classeng_1_1InputManager_1a5634cdb545d4792840efa75f09120463)`(`[`InputManager`](#classeng_1_1InputManager)` &&) = delete` |
`public `[`InputManager`](#classeng_1_1InputManager)`&`[`operator=`](#classeng_1_1InputManager_1a37a878c40017c9f7ffc03d79c560aa7a)`(const `[`InputManager`](#classeng_1_1InputManager)` &) = delete` |
`public `[`InputManager`](#classeng_1_1InputManager)`&`[`operator=`](#classeng_1_1InputManager_1a392fb0cdcc8b1763c131d4c1f10f3022)`(`[`InputManager`](#classeng_1_1InputManager)` &&) = delete` |
`public void `[`SetKeyPressed`](#classeng_1_1InputManager_1aa2bd26f69b92f22852dab3624e4a6722)`(int key,bool pressed)` | Updates the pressed state of a key.
`public bool `[`IsKeyPressed`](#classeng_1_1InputManager_1a4f189a35b5e1a961b04f57be0e81a787)`(int key)` | Checks if a key is currently pressed.
`public void `[`SetMouseButtonPressed`](#classeng_1_1InputManager_1abf7e42e7b7b8d28abc5302267beaeb31)`(int button,bool pressed)` | Updates the pressed state of a mouse button.
`public bool `[`IsMouseButtonPressed`](#classeng_1_1InputManager_1aec9debe4e3772b9a8b290cfad12ec650)`(int button)` | Checks if a mouse button is currently pressed.
`public void `[`SetMousePositionOld`](#classeng_1_1InputManager_1ad46fef883a1ea8e9fec7816155af2970)`(const glm::vec2 & pos)` | Sets the previous frame's mouse position.
`public const glm::vec2 & `[`GetMousePositionOld`](#classeng_1_1InputManager_1ae8d8ff409d70db69d5e47e94ef556e0e)`() const` | Gets the previous frame's mouse position.
`public void `[`SetMousePositionCurrent`](#classeng_1_1InputManager_1a9681bb2debcd5fd9db2920a09a1bbda3)`(const glm::vec2 & pos)` | Sets the current frame's mouse position.
`public const glm::vec2 & `[`GetMousePositionCurrent`](#classeng_1_1InputManager_1a949d39be635f5eb40302e2c805e11f3a)`() const` | Gets the current frame's mouse position.

## Members

#### `public  `[`InputManager`](#classeng_1_1InputManager_1a44581c08b2496bfc61497e6cb18a12e7)`() = default`

#### `public  `[`InputManager`](#classeng_1_1InputManager_1ae13f4a9785ced5e8304401ebbd67850d)`(const `[`InputManager`](#classeng_1_1InputManager)` &) = delete`

#### `public  `[`InputManager`](#classeng_1_1InputManager_1a5634cdb545d4792840efa75f09120463)`(`[`InputManager`](#classeng_1_1InputManager)` &&) = delete`

#### `public `[`InputManager`](#classeng_1_1InputManager)`&`[`operator=`](#classeng_1_1InputManager_1a37a878c40017c9f7ffc03d79c560aa7a)`(const `[`InputManager`](#classeng_1_1InputManager)` &) = delete`

#### `public `[`InputManager`](#classeng_1_1InputManager)`&`[`operator=`](#classeng_1_1InputManager_1a392fb0cdcc8b1763c131d4c1f10f3022)`(`[`InputManager`](#classeng_1_1InputManager)` &&) = delete`

#### `public void `[`SetKeyPressed`](#classeng_1_1InputManager_1aa2bd26f69b92f22852dab3624e4a6722)`(int key,bool pressed)`

Updates the pressed state of a key.

#### Parameters

*   `key` The key code.

*   `pressed` true if the key is pressed, false otherwise.

#### `public bool `[`IsKeyPressed`](#classeng_1_1InputManager_1a4f189a35b5e1a961b04f57be0e81a787)`(int key)`

Checks if a key is currently pressed.

#### Parameters

*   `key` The key code.

#### Returns

true if the key is pressed, false otherwise.

#### `public void `[`SetMouseButtonPressed`](#classeng_1_1InputManager_1abf7e42e7b7b8d28abc5302267beaeb31)`(int button,bool pressed)`

Updates the pressed state of a mouse button.

#### Parameters

*   `button` The mouse button code.

*   `pressed` true if the button is pressed, false otherwise.

#### `public bool `[`IsMouseButtonPressed`](#classeng_1_1InputManager_1aec9debe4e3772b9a8b290cfad12ec650)`(int button)`

Checks if a mouse button is currently pressed.

#### Parameters

*   `button` The mouse button code.

#### Returns

true if the button is pressed, false otherwise.

#### `public void `[`SetMousePositionOld`](#classeng_1_1InputManager_1ad46fef883a1ea8e9fec7816155af2970)`(const glm::vec2 & pos)`

Sets the previous frame's mouse position.

#### Parameters

*   `pos` The mouse position.

#### `public const glm::vec2 & `[`GetMousePositionOld`](#classeng_1_1InputManager_1ae8d8ff409d70db69d5e47e94ef556e0e)`() const`

Gets the previous frame's mouse position.

#### Returns

Reference to the mouse position.

#### `public void `[`SetMousePositionCurrent`](#classeng_1_1InputManager_1a9681bb2debcd5fd9db2920a09a1bbda3)`(const glm::vec2 & pos)`

Sets the current frame's mouse position.

#### Parameters

*   `pos` The mouse position.

#### `public const glm::vec2 & `[`GetMousePositionCurrent`](#classeng_1_1InputManager_1a949d39be635f5eb40302e2c805e11f3a)`() const`

Gets the current frame's mouse position.

#### Returns

Reference to the mouse position.

# class `eng::Material`

Represents a surface's visual properties, including shader and parameters.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public void `[`SetShaderProgram`](#classeng_1_1Material_1a880479bccd53086eebccdaf73b830548)`(const std::shared_ptr< `[`ShaderProgram`](#classeng_1_1ShaderProgram)` > & shaderProgram)` | Sets the shader program used by this material.
`public `[`ShaderProgram`](#classeng_1_1ShaderProgram)`*`[`GetShaderProgram`](#classeng_1_1Material_1aad5a812284c2cf8c4ebc6451fdb0fb23)`()` | Gets the shader program used by this material.
`public void `[`SetParam`](#classeng_1_1Material_1a5881a2d2646453e09c72287be3ea83a3)`(const std::string & name,float value)` | Sets a float parameter (uniform) for the material.
`public void `[`SetParam`](#classeng_1_1Material_1a39ab846a7781efbc5a64f598b9eeb9b3)`(const std::string & name,float v0,float v1)` | Sets a vec2 parameter (two floats) for the material.
`public void `[`Bind`](#classeng_1_1Material_1a258dbeaa1fdf72d495dfecd55a819d8f)`()` | Binds the material (shader and parameters) for rendering.

## Members

#### `public void `[`SetShaderProgram`](#classeng_1_1Material_1a880479bccd53086eebccdaf73b830548)`(const std::shared_ptr< `[`ShaderProgram`](#classeng_1_1ShaderProgram)` > & shaderProgram)`

Sets the shader program used by this material.

#### Parameters

*   `shaderProgram` Shared pointer to the shader program.

#### `public `[`ShaderProgram`](#classeng_1_1ShaderProgram)`*`[`GetShaderProgram`](#classeng_1_1Material_1aad5a812284c2cf8c4ebc6451fdb0fb23)`()`

Gets the shader program used by this material.

#### Returns

Pointer to the shader program.

#### `public void `[`SetParam`](#classeng_1_1Material_1a5881a2d2646453e09c72287be3ea83a3)`(const std::string & name,float value)`

Sets a float parameter (uniform) for the material.

#### Parameters

*   `name` The name of the parameter.

*   `value` The value to set.

#### `public void `[`SetParam`](#classeng_1_1Material_1a39ab846a7781efbc5a64f598b9eeb9b3)`(const std::string & name,float v0,float v1)`

Sets a vec2 parameter (two floats) for the material.

#### Parameters

*   `name` The name of the parameter.

*   `v0` The first component.

*   `v1` The second component.

#### `public void `[`Bind`](#classeng_1_1Material_1a258dbeaa1fdf72d495dfecd55a819d8f)`()`

Binds the material (shader and parameters) for rendering.

# class `eng::Mesh`

Represents a 3D geometry consisting of vertices and optional indices.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public  `[`Mesh`](#classeng_1_1Mesh_1a371ef52038cc08554f7fe14007b2d30d)`(const `[`VertexLayout`](#structeng_1_1VertexLayout)` & layout,const std::vector< float > & vertices,const std::vector< uint32_t > & indices)` | Constructs a mesh from vertex and index data.
`public  `[`Mesh`](#classeng_1_1Mesh_1a0ab8d78206e59153b0623a524c074620)`(const `[`VertexLayout`](#structeng_1_1VertexLayout)` & layout,const std::vector< float > & vertices)` | Constructs a mesh from vertex data only.
`public  `[`Mesh`](#classeng_1_1Mesh_1a20559e7a62d6116203b5aeeef192767a)`(const `[`Mesh`](#classeng_1_1Mesh)` &) = delete` |
`public `[`Mesh`](#classeng_1_1Mesh)`&`[`operator=`](#classeng_1_1Mesh_1a30f865d05a9d00bc79938baf655bdccf)`(const `[`Mesh`](#classeng_1_1Mesh)` &) = delete` |
`public void `[`Bind`](#classeng_1_1Mesh_1a8c37982b3b36f3ea3296403e53e330f3)`() const` | Binds the mesh's VAO for rendering.
`public void `[`Draw`](#classeng_1_1Mesh_1abf017d440d7b783970859657a089c276)`() const` | Draws the mesh using glDrawElements or glDrawArrays.

## Members

#### `public  `[`Mesh`](#classeng_1_1Mesh_1a371ef52038cc08554f7fe14007b2d30d)`(const `[`VertexLayout`](#structeng_1_1VertexLayout)` & layout,const std::vector< float > & vertices,const std::vector< uint32_t > & indices)`

Constructs a mesh from vertex and index data.

#### Parameters

*   `layout` The layout of the vertices.

*   `vertices` The vertex data.

*   `indices` The index data.

#### `public  `[`Mesh`](#classeng_1_1Mesh_1a0ab8d78206e59153b0623a524c074620)`(const `[`VertexLayout`](#structeng_1_1VertexLayout)` & layout,const std::vector< float > & vertices)`

Constructs a mesh from vertex data only.

#### Parameters

*   `layout` The layout of the vertices.

*   `vertices` The vertex data.

#### `public  `[`Mesh`](#classeng_1_1Mesh_1a20559e7a62d6116203b5aeeef192767a)`(const `[`Mesh`](#classeng_1_1Mesh)` &) = delete`

#### `public `[`Mesh`](#classeng_1_1Mesh)`&`[`operator=`](#classeng_1_1Mesh_1a30f865d05a9d00bc79938baf655bdccf)`(const `[`Mesh`](#classeng_1_1Mesh)` &) = delete`

#### `public void `[`Bind`](#classeng_1_1Mesh_1a8c37982b3b36f3ea3296403e53e330f3)`() const`

Binds the mesh's VAO for rendering.

#### `public void `[`Draw`](#classeng_1_1Mesh_1abf017d440d7b783970859657a089c276)`() const`

Draws the mesh using glDrawElements or glDrawArrays.

# class `eng::MeshComponent`

    class eng::MeshComponent
      : public eng::Component

[Component](#classeng_1_1Component) that encapsulates a mesh and a material for rendering.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public  `[`MeshComponent`](#classeng_1_1MeshComponent_1af1524cbdbf3aa9eb612781d113ab984f)`(`[`const](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968) std::shared_ptr< [Material`](#classeng_1_1Material)` > & material,`[`const](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968) std::shared_ptr< [Mesh`](#classeng_1_1Mesh)` > & mesh)` | Constructs a [MeshComponent](#classeng_1_1MeshComponent).
`public virtual `[`void`](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968)` `[`Update`](#classeng_1_1MeshComponent_1a350821968316c6f14eaff2afa438a5b8)`(`[`float`](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968)` deltaTime)` | Updates the mesh component (handles rendering submission).

## Members

#### `public  `[`MeshComponent`](#classeng_1_1MeshComponent_1af1524cbdbf3aa9eb612781d113ab984f)`(`[`const](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968) std::shared_ptr< [Material`](#classeng_1_1Material)` > & material,`[`const](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968) std::shared_ptr< [Mesh`](#classeng_1_1Mesh)` > & mesh)`

Constructs a [MeshComponent](#classeng_1_1MeshComponent).

#### Parameters

*   `material` Shared pointer to the material.

*   `mesh` Shared pointer to the mesh.

#### `public virtual `[`void`](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968)` `[`Update`](#classeng_1_1MeshComponent_1a350821968316c6f14eaff2afa438a5b8)`(`[`float`](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968)` deltaTime)`

Updates the mesh component (handles rendering submission).

#### Parameters

*   `deltaTime` The time since the last frame in seconds.

# class `eng::PlayerControllerComponent`

    class eng::PlayerControllerComponent
      : public eng::Component

[Component](#classeng_1_1Component) that provides player-controlled movement and rotation.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public virtual `[`void`](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968)` `[`Update`](#classeng_1_1PlayerControllerComponent_1a06f67cbec9fb4440cc4d68d8de5d216f)`(`[`float`](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968)` deltaTime)` | Updates the player controller, processing input for movement and rotation.

## Members

#### `public virtual `[`void`](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968)` `[`Update`](#classeng_1_1PlayerControllerComponent_1a06f67cbec9fb4440cc4d68d8de5d216f)`(`[`float`](#classeng_1_1Component_1aa26ddb13c406341330e740c0ccf00968)` deltaTime)`

Updates the player controller, processing input for movement and rotation.

#### Parameters

*   `deltaTime` The time since the last frame in seconds.

# class `eng::RenderQueue`

Collects render commands and executes them in order.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public void `[`Submit`](#classeng_1_1RenderQueue_1ab8a31bf498f8f5931a034f025fcdfa0f)`(const `[`RenderCommand`](#structeng_1_1RenderCommand)` & command)` | Submits a render command to the queue.
`public void `[`Draw`](#classeng_1_1RenderQueue_1a2bd2c9b3041da50e983e50c6d86bce52)`(`[`GraphicsAPI`](#classeng_1_1GraphicsAPI)`& graphicsAPI,const`[`CameraData`](#structeng_1_1CameraData)` & cameraData)` | Executes all submitted render commands.

## Members

#### `public void `[`Submit`](#classeng_1_1RenderQueue_1ab8a31bf498f8f5931a034f025fcdfa0f)`(const `[`RenderCommand`](#structeng_1_1RenderCommand)` & command)`

Submits a render command to the queue.

#### Parameters

*   `command` The render command to submit.

#### `public void `[`Draw`](#classeng_1_1RenderQueue_1a2bd2c9b3041da50e983e50c6d86bce52)`(`[`GraphicsAPI`](#classeng_1_1GraphicsAPI)`& graphicsAPI,const`[`CameraData`](#structeng_1_1CameraData)` & cameraData)`

Executes all submitted render commands.

#### Parameters

*   `graphicsAPI` Reference to the graphics API for binding and drawing.

*   `cameraData` Data about the camera to use for rendering.

# class `eng::Scene`

Manages a collection of game objects and the active camera.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public void `[`Update`](#classeng_1_1Scene_1a50f93aef56e8d341529e0f13501f7a70)`(float deltaTime)` | Updates all active game objects in the scene.
`public void `[`Clear`](#classeng_1_1Scene_1a2ee4e7caf0d6af65a6db1862656e832d)`()` | Clears all game objects from the scene.
`public `[`GameObject`](#classeng_1_1GameObject)`*`[`CreateObject`](#classeng_1_1Scene_1a6940cd943ba1d974b416c5d66842bba8)`(const std::string & name,`[`GameObject`](#classeng_1_1GameObject)` * parent)` | Creates a new game object in the scene.
`public template<>`  <br/>`inline T * `[`CreateObject`](#classeng_1_1Scene_1a3b8b713847e77e3d1691f5694e02183b)`(const std::string & name,`[`GameObject`](#classeng_1_1GameObject)` * parent)` | Creates a new game object of a specific type in the scene.
`public bool `[`SetParent`](#classeng_1_1Scene_1a86ba9d5c6335073ccca3a6f55309c9b4)`(`[`GameObject`](#classeng_1_1GameObject)` * obj,`[`GameObject`](#classeng_1_1GameObject)` * parent)` | Changes the parent of a game object.
`public void `[`SetMainCamera`](#classeng_1_1Scene_1a4737d06050229d3d4b72114443798a67)`(`[`GameObject`](#classeng_1_1GameObject)` * camera)` | Sets the main camera for the scene.
`public `[`GameObject`](#classeng_1_1GameObject)`*`[`GetMainCamera`](#classeng_1_1Scene_1ac472b2b73923554f698a0847f7207b8c)`()` | Gets the main camera of the scene.

## Members

#### `public void `[`Update`](#classeng_1_1Scene_1a50f93aef56e8d341529e0f13501f7a70)`(float deltaTime)`

Updates all active game objects in the scene.

#### Parameters

*   `deltaTime` The time since the last frame in seconds.

#### `public void `[`Clear`](#classeng_1_1Scene_1a2ee4e7caf0d6af65a6db1862656e832d)`()`

Clears all game objects from the scene.

#### `public `[`GameObject`](#classeng_1_1GameObject)`*`[`CreateObject`](#classeng_1_1Scene_1a6940cd943ba1d974b416c5d66842bba8)`(const std::string & name,`[`GameObject`](#classeng_1_1GameObject)` * parent)`

Creates a new game object in the scene.

#### Parameters

*   `name` The name of the new object.

*   `parent` Pointer to the parent object, or nullptr if it's a root object.

#### Returns

Pointer to the created [GameObject](#classeng_1_1GameObject).

#### `public template<>`  <br/>`inline T * `[`CreateObject`](#classeng_1_1Scene_1a3b8b713847e77e3d1691f5694e02183b)`(const std::string & name,`[`GameObject`](#classeng_1_1GameObject)` * parent)`

Creates a new game object of a specific type in the scene.

#### Parameters

*   `T` The type of the game object.

#### Parameters

*   `name` The name of the new object.

*   `parent` Pointer to the parent object, or nullptr if it's a root object.

#### Returns

Pointer to the created object.

#### `public bool `[`SetParent`](#classeng_1_1Scene_1a86ba9d5c6335073ccca3a6f55309c9b4)`(`[`GameObject`](#classeng_1_1GameObject)` * obj,`[`GameObject`](#classeng_1_1GameObject)` * parent)`

Changes the parent of a game object.

#### Parameters

*   `obj` Pointer to the object to reparent.

*   `parent` Pointer to the new parent object.

#### Returns

true if successful, false otherwise.

#### `public void `[`SetMainCamera`](#classeng_1_1Scene_1a4737d06050229d3d4b72114443798a67)`(`[`GameObject`](#classeng_1_1GameObject)` * camera)`

Sets the main camera for the scene.

#### Parameters

*   `camera` Pointer to the camera [GameObject](#classeng_1_1GameObject).

#### `public `[`GameObject`](#classeng_1_1GameObject)`*`[`GetMainCamera`](#classeng_1_1Scene_1ac472b2b73923554f698a0847f7207b8c)`()`

Gets the main camera of the scene.

#### Returns

Pointer to the main camera object.

# class `eng::ShaderProgram`

Manages an OpenGL shader program, including uniforms and binding.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public  `[`ShaderProgram`](#classeng_1_1ShaderProgram_1a790b2b263c45f253c36afaae120ec790)`() = delete` |
`public  `[`ShaderProgram`](#classeng_1_1ShaderProgram_1ab215a50910c09d48b31839ce5b08b91e)`(const `[`ShaderProgram`](#classeng_1_1ShaderProgram)` &) = delete` |
`public `[`ShaderProgram`](#classeng_1_1ShaderProgram)`&`[`operator=`](#classeng_1_1ShaderProgram_1abeffc609d5ff441723476f4886ee841c)`(const `[`ShaderProgram`](#classeng_1_1ShaderProgram)` &) = delete` |
`public  explicit `[`ShaderProgram`](#classeng_1_1ShaderProgram_1a76d7823a35b429831d5e307e05ef8b13)`(GLuint shaderProgramID)` | Constructs a [ShaderProgram](#classeng_1_1ShaderProgram) with an existing OpenGL shader program ID.
`public  `[`~ShaderProgram`](#classeng_1_1ShaderProgram_1af237e7ccbaff4a5bd5bc49b219c78b66)`()` | Destructor. Deletes the OpenGL shader program.
`public void `[`Bind`](#classeng_1_1ShaderProgram_1ab8318c40bb980f6b2c4711402699a941)`() const` | Binds the shader program for rendering.
`public GLint `[`GetUniformLocation`](#classeng_1_1ShaderProgram_1a255b9800814e1be08ef54cbe96247c39)`(const std::string & name)` | Gets the location of a uniform variable.
`public void `[`SetUniform`](#classeng_1_1ShaderProgram_1a8b57142aa8266162349a5846c4f6cb6c)`(const std::string & name,float value)` | Sets a float uniform.
`public void `[`SetUniform`](#classeng_1_1ShaderProgram_1a8cf624d65d2545869fe75fc65de891ed)`(const std::string & name,float v0,float v1)` | Sets a vec2 uniform (two floats).
`public void `[`SetUniform`](#classeng_1_1ShaderProgram_1a63a9a0b94421d25254140402b11da75b)`(const std::string & name,const glm::mat4 & mat)` | Sets a mat4 uniform.

## Members

#### `public  `[`ShaderProgram`](#classeng_1_1ShaderProgram_1a790b2b263c45f253c36afaae120ec790)`() = delete`

#### `public  `[`ShaderProgram`](#classeng_1_1ShaderProgram_1ab215a50910c09d48b31839ce5b08b91e)`(const `[`ShaderProgram`](#classeng_1_1ShaderProgram)` &) = delete`

#### `public `[`ShaderProgram`](#classeng_1_1ShaderProgram)`&`[`operator=`](#classeng_1_1ShaderProgram_1abeffc609d5ff441723476f4886ee841c)`(const `[`ShaderProgram`](#classeng_1_1ShaderProgram)` &) = delete`

#### `public  explicit `[`ShaderProgram`](#classeng_1_1ShaderProgram_1a76d7823a35b429831d5e307e05ef8b13)`(GLuint shaderProgramID)`

Constructs a [ShaderProgram](#classeng_1_1ShaderProgram) with an existing OpenGL shader program ID.

#### Parameters

*   `shaderProgramID` The OpenGL ID of the shader program.

#### `public  `[`~ShaderProgram`](#classeng_1_1ShaderProgram_1af237e7ccbaff4a5bd5bc49b219c78b66)`()`

Destructor. Deletes the OpenGL shader program.

#### `public void `[`Bind`](#classeng_1_1ShaderProgram_1ab8318c40bb980f6b2c4711402699a941)`() const`

Binds the shader program for rendering.

#### `public GLint `[`GetUniformLocation`](#classeng_1_1ShaderProgram_1a255b9800814e1be08ef54cbe96247c39)`(const std::string & name)`

Gets the location of a uniform variable.

#### Parameters

*   `name` The name of the uniform variable.

#### Returns

The location of the uniform, or -1 if not found.

#### `public void `[`SetUniform`](#classeng_1_1ShaderProgram_1a8b57142aa8266162349a5846c4f6cb6c)`(const std::string & name,float value)`

Sets a float uniform.

#### Parameters

*   `name` The name of the uniform.

*   `value` The value to set.

#### `public void `[`SetUniform`](#classeng_1_1ShaderProgram_1a8cf624d65d2545869fe75fc65de891ed)`(const std::string & name,float v0,float v1)`

Sets a vec2 uniform (two floats).

#### Parameters

*   `name` The name of the uniform.

*   `v0` The first component.

*   `v1` The second component.

#### `public void `[`SetUniform`](#classeng_1_1ShaderProgram_1a63a9a0b94421d25254140402b11da75b)`(const std::string & name,const glm::mat4 & mat)`

Sets a mat4 uniform.

#### Parameters

*   `name` The name of the uniform.

*   `mat` The 4x4 matrix to set.

# struct `eng::CameraData`

Contains view and projection matrices for rendering.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public glm::mat4 `[`viewMatrix`](#structeng_1_1CameraData_1a644b67cac3edea4b20d17264b03f281a) | The view matrix (camera position and orientation).
`public glm::mat4 `[`projectionMatrix`](#structeng_1_1CameraData_1af0366ae4d46a04817a608e97348c8485) | The projection matrix (field of view, aspect ratio, etc.).

## Members

#### `public glm::mat4 `[`viewMatrix`](#structeng_1_1CameraData_1a644b67cac3edea4b20d17264b03f281a)

The view matrix (camera position and orientation).

#### `public glm::mat4 `[`projectionMatrix`](#structeng_1_1CameraData_1af0366ae4d46a04817a608e97348c8485)

The projection matrix (field of view, aspect ratio, etc.).

# struct `eng::RenderCommand`

A command containing all information needed to draw an object.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public std::shared_ptr< `[`Mesh`](#classeng_1_1Mesh)`>`[`mesh`](#structeng_1_1RenderCommand_1a3101606a535b6b019b3400506cc535dc) | Pointer to the mesh to draw.
`public std::shared_ptr< `[`Material`](#classeng_1_1Material)`>`[`material`](#structeng_1_1RenderCommand_1a7bf31f06874ddab131c4675a379347ef) | Pointer to the material to use.
`public glm::mat4 `[`modelMatrix`](#structeng_1_1RenderCommand_1a5334638a18a9b4f29da72b8ca749276c) | The transformation matrix of the object.

## Members

#### `public std::shared_ptr< `[`Mesh`](#classeng_1_1Mesh)`>`[`mesh`](#structeng_1_1RenderCommand_1a3101606a535b6b019b3400506cc535dc)

Pointer to the mesh to draw.

#### `public std::shared_ptr< `[`Material`](#classeng_1_1Material)`>`[`material`](#structeng_1_1RenderCommand_1a7bf31f06874ddab131c4675a379347ef)

Pointer to the material to use.

#### `public glm::mat4 `[`modelMatrix`](#structeng_1_1RenderCommand_1a5334638a18a9b4f29da72b8ca749276c)

The transformation matrix of the object.

# struct `eng::VertexElement`

Describes a single element of a vertex (e.g., position, color).

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public GLuint `[`index`](#structeng_1_1VertexElement_1aca9a8fc7092fd5692959c74b35b3f3a6) | Attribute location in the shader.
`public GLuint `[`size`](#structeng_1_1VertexElement_1a8cf30334ecfc9e276af83a8c6e6ab8da) | Number of components (1, 2, 3, or 4).
`public GLuint `[`type`](#structeng_1_1VertexElement_1abbe65ca6c70501d71ee37d87023f34d5) | Data type (e.g., GL\_FLOAT).
`public uint32_t `[`offset`](#structeng_1_1VertexElement_1aafea2af4c85a23c898d9c844e9caef69) | Byte offset from the start of the vertex.

## Members

#### `public GLuint `[`index`](#structeng_1_1VertexElement_1aca9a8fc7092fd5692959c74b35b3f3a6)

Attribute location in the shader.

#### `public GLuint `[`size`](#structeng_1_1VertexElement_1a8cf30334ecfc9e276af83a8c6e6ab8da)

Number of components (1, 2, 3, or 4).

#### `public GLuint `[`type`](#structeng_1_1VertexElement_1abbe65ca6c70501d71ee37d87023f34d5)

Data type (e.g., GL\_FLOAT).

#### `public uint32_t `[`offset`](#structeng_1_1VertexElement_1aafea2af4c85a23c898d9c844e9caef69)

Byte offset from the start of the vertex.

# struct `eng::VertexLayout`

Describes the layout of a full vertex in a buffer.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public std::vector< `[`VertexElement`](#structeng_1_1VertexElement)`>`[`elements`](#structeng_1_1VertexLayout_1afea25b32f1e48acdbe76e8b532965e55) | List of vertex elements.
`public uint32_t `[`stride`](#structeng_1_1VertexLayout_1ac50083f38e9a0be7821563e2a1791471) | Total size of a single vertex in bytes.

## Members

#### `public std::vector< `[`VertexElement`](#structeng_1_1VertexElement)`>`[`elements`](#structeng_1_1VertexLayout_1afea25b32f1e48acdbe76e8b532965e55)

List of vertex elements.

#### `public uint32_t `[`stride`](#structeng_1_1VertexLayout_1ac50083f38e9a0be7821563e2a1791471)

Total size of a single vertex in bytes.

# class `Game`

    class Game
      : public eng::Application

The main game class which inherits from the engine's Application class.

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

*   `deltaTime` The time since the last frame.

#### `public virtual void `[`Destroy`](#classGame_1a3412fd18c84dec3f0b7d29d1b9f86632)`()`

Cleans up game resources.

# class `TestObject`

    class TestObject
      : public eng::GameObject

A sample game object used for testing engine functionality.

## Summary

Members                        | Descriptions\
\--------------------------------|---------------------------------------------
`public  `[`TestObject`](#classTestObject_1a3d0036f18982129567596b06d72087b6)`()` |
`public virtual void `[`Update`](#classTestObject_1ae9d2c568d961c805726f4cadca82baf3)`(float deltaTime)` | Updates the [TestObject](#classTestObject)'s state.

## Members

#### `public  `[`TestObject`](#classTestObject_1a3d0036f18982129567596b06d72087b6)`()`

#### `public virtual void `[`Update`](#classTestObject_1ae9d2c568d961c805726f4cadca82baf3)`(float deltaTime)`

Updates the [TestObject](#classTestObject)'s state.

#### Parameters

*   `deltaTime` The time since the last frame.

Generated by [Moxygen](https://sourcey.com/moxygen)
