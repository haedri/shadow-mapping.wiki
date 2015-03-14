## Part 4 : multiple lights / forward rendering

### Introduction

There are lots of techniques to render multiple lights, usually you will hear about deferred shading, it seems to be the most common approach nowadays. But here we will focus here on forward rendering, it's easier to work with and it will work on desktop & mobile (even old devices).

A simple approach that could work in our case (few lights) is to use an array of depth map textures and combine them when rendering the scene. Problem is that it might work here but in a real test case you will quickly run out of available textures units and it will be hardware dependent, so we will not do that.

Instead we will have a forward rendering approach, again there are lots of ways to implement this but basically what we will do is:

1. Render all depth maps to their own texture (as we do currently)
2. Create all shadow maps for the scene and blend them in a single texture (new step)
3. Render the scene using the texture from previous point to display shadows (scene shader highly modified)

In point 2 the scene geometry will be rendered one time per lights, which of course is the downside of this approach. We could also combine steps 2 & 3 (adding a final pass in step 2) but it is easier to understand that way.

### New scene frame buffer

#### Exercise

* Create an intermediate frame buffer that will just be an exact replica of what is actually displayed on screen
* It should have its own shader (based on `SimpleTextureShader`), and copied/pasted shaders from the scene

#### Notes

* The resulting screenshot must be exactly the same as the screen screenshot (size,…) but using its own (copied) shaders.

#### Solution

First we have to duplicate some elements:

* `SimpleTextureShader` (from tools package) to `ShadowMapShader`
* `scene_v.glsl` to `shadows_v.glsl`
* `scene_f.glsl` to `shadows_f.glsl`

And adapt the code (`MainScreen`)

```java
private ShaderProgram                	shaderProgramShadows;
private ModelBatch                    	modelBatchShadows;
private ModelInstance                	modelInstanceShadows;
public void initShaders()
{
	...
    
	shaderProgramShadows = setupShader("shadows");
	modelBatchShadows = new ModelBatch(new DefaultShaderProvider()
	{
    	@Override
    	protected Shader createShader(final Renderable renderable)
    	{
        	return new ShadowMapShader(renderable, shaderProgram);
    	}
	});
}

/**
 * Render the scene shadow map
 */
public void renderShadows()
{
	if (frameBufferShadows == null)
	{
    	frameBufferShadows = new FrameBuffer(Format.RGBA8888, Gdx.graphics.getWidth(), Gdx.graphics.getHeight(), true);
	}
	frameBufferShadows.begin();
	Gdx.gl.glClearColor(0, 0, 0, 1);
	Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT | GL20.GL_DEPTH_BUFFER_BIT);
	currentLight.applyToShader(shaderProgramShadows);
	modelBatchShadows.begin(camera);
	modelBatchShadows.render(modelInstance);
	modelBatchShadows.end();
	if (takeScreenshots)
	{
    	ScreenshotFactory.saveScreenshot(frameBufferShadows.getWidth(), frameBufferShadows.getHeight(), "shadows");
	}
	frameBufferShadows.end();
}

/**
 * Render a frame
 */
@Override
public void render(final float delta)
{
	act(delta);
	currentLight.render(modelInstance);
	renderShadows();
	renderScene();
}
```

This is fairly easy, just copy/paste/adapt existing rendering code, make sure the frame buffer is the same size as the screen, and don't mess up the renamed variables. To make sure the new shader is really used you can slightly modify it and see if modifications appear in the screenshots.

When taking screenshots the scene and shadow screenshots must be the same.

***
### Shadows frame buffer (1 light)

#### Exercise

* Instead of rendering the whole scene, just render the light map (lighten areas that are not in shadows)

#### Notes

* We start here with a black screen and lighten the pixels (in the shader) that are not in shadows

#### Solution

Just adapt the shadows fragment shader, we don't need to use the actual texture color now we just have to insert the shadow/light part on to the final image.

```glsl
void main()
{
	float intensity=0.0;
	// Make sure the point is in the field of view of the light
	// and also that it is not behind it
	vec3 lightDirection=v_position.xyz-u_lightPosition;
	float lenToLight=length(lightDirection)/u_cameraFar;
	float lenDepthMap= textureCube(u_depthMap, lightDirection).a;
	// If can not be viewed by light > shadows
	if(lenDepthMap<lenToLight-0.005){
    		intensity=0.4;
	}else{
    		intensity=0.4+0.6*(1.0-lenToLight);
	}
	gl_FragColor 	= vec4(intensity);
}
```

And now the frame buffer should just contain lighting information

<p align="center">[[/images/image_20.png|width=600px]]</p>

***
### Applying shadows frame buffer

#### Exercise

* Use the texture from previous frame buffer to render shadows on the final render

#### Notes

* When drawing a pixel you will need to get the pixel color (light information) from the previous frame buffer
* `gl_FragCoord` fragment shader variable contains the coordinates of the pixel being drawn (coordinate is in pixel, so you need the screen width/height to get a `[0,1]` value)

#### Solution

The idea now is to remove our current light calculation in the scene shader, instead we will use lighting information from the shadow framebuffer.

So for every pixel in the scene shader we will need to retrieve the pixel at the same position in the shadow framebuffer and multiply its alpha value. It's fairly easy to know what pixel is being drawn from within the fragment shader, problem is that this pixel is in screen coordinates (pixels) and the texture from the framebuffer is in `[0,1]` range coordinates, so we need to know the screen size to adjust variables.

Let's send all these informations to the scene shader

```java
/**
 * Render the main scene, final render
 */
public void renderScene()
{
	Gdx.gl.glClearColor(0, 0, 0, 1);
	Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT | GL20.GL_DEPTH_BUFFER_BIT);
	shaderProgram.begin();
	final int textureNum = 4;
	frameBufferShadows.getColorBufferTexture().bind(textureNum);
	shaderProgram.setUniformi("u_shadows", textureNum);
	shaderProgram.setUniformf("u_screenWidth", Gdx.graphics.getWidth());
	shaderProgram.setUniformf("u_screenHeight", Gdx.graphics.getHeight());
	shaderProgram.end();
       	 
	modelBatch.begin(camera);
	...
}
```

The previous call to `currentLight.applyToShader(shaderProgram);` is removed as we won't use it anymore and instead we bind the framebuffer texture and we send the screen size to the shader.

In the scene vertex shader we just remove unnecessary code, everything related to light calculation is not necessary anymore

```glsl
uniform mat4 u_projViewTrans;
uniform mat4 u_worldTrans;
uniform mat3 u_normalMatrix;
//uniform mat4 u_lightTrans;
varying vec2 v_texCoords0;
varying float v_intensity;
//varying vec4 v_positionLightTrans;
//varying vec4 v_position;
void main()
{
	// Vertex position after transformation
	vec4 pos = u_worldTrans * vec4(a_position, 1.0);
	gl_Position = u_projViewTrans * pos;
	v_texCoords0 = a_texCoord0;
...
```

And in the fragment shader we should now apply shadow map from the framebuffer

```glsl
uniform sampler2D u_diffuseTexture;
uniform sampler2D u_shadows;
uniform float u_screenWidth;
uniform float u_screenHeight;
varying vec2 v_texCoords0;
varying float v_intensity;
void main()
{
	vec4 finalColor  = texture2D(u_diffuseTexture, v_texCoords0);
	finalColor.rgb   = finalColor.rgb*v_intensity;
	// Retrieve the shadow color from shadow map
	vec2 c= gl_FragCoord.xy;
	c.x/=u_screenWidth;
	c.y/=u_screenHeight;
	vec4 color=texture2D(u_shadows,c);
    
	// Apply shadow
	finalColor.rgb*=color.a;
    
	gl_FragColor 	= finalColor;
}
```

The code is quite easy to understand, we retrieve the pixel in the frame buffer and apply it to the current pixel we are writing on the screen.

The final result should be the same as before as we didn't change anything to lights yet, except shadows are now rendered separately.

<p align="center">[[/images/image_21.png|width=600px]]</p><p align="center">[[/images/image_22.png|width=600px]]</p>

<p align="center">[[/images/image_23.png|width=600px]]</p>

***
### Multi pass shader

#### Exercise

* Add a new point light on the torch `(0, 13.8, 32)`
* Render shadows/lights from those 2 point lights on the shadow framebuffer
* Reinsert the old directional light

#### Notes

* The easiest solution is to change the render function in the shader, rendering the geometry multiple times (one per light)
* Default color is pitch black, we just need to add lights on each passes
* Shadows/lights from each lights are rendered on top of each other using an additive blending for example `context.setBlending(true, GL20.GL_ONE, GL20.GL_ONE);`

#### Solution

This is probably the hardest part to understand if you are not very familiar with 3d, depth buffer and so one. And again there are lots of different techniques possible to achieve the same result.

##### Multiple lights

First let's add some code to handle multiple lights and remove reference to `currentLight` variable

```java
public ArrayList<Light> lights = new ArrayList<Light>();
public void init()
{
	...
	lights.add(new PointLight(this, new Vector3(-25.5f, 12.0f, -26)));
	lights.add(new PointLight(this, new Vector3(0f, 13.8f, 32)));
}
/**
 * Render the scene shadow map
 */
public void renderShadows()
{
	...
	//currentLight.applyToShader(shaderProgramShadows);
	...
}

public void render(final float delta)
{
	act(delta);
	for (Light light : lights)
	{
    		light.render(modelInstance);
	}
	renderShadows();
	renderScene();
}
```

If you try to render the scene at this point there should be no light at all, but if you take a screenshot you will get the depth maps for the 2 lights.

##### Combining shadow maps

What we will try to do now is to change the shadow framebuffer so that it will combine all shadow maps in a single image

<p align="center">[[/images/image_24.png|width=600px]]</p><p align="center">[[/images/image_25.png|width=600px]]</p>

<p align="center">[[/images/image_26.png|width=600px]]</p>

We will work on the `ShadowMapShader`, first add a reference to *MainScreen* (it must also be added in the `initShaders` function)

```java
public MainScreen	mainScreen;
public ShadowMapShader(final Renderable renderable, final ShaderProgram shaderProgramModelBorder, final MainScreen mainScreen)
{
	this.mainScreen = mainScreen;
```

And then let's work on the render function:

```java
public void render(final Renderable renderable, final Attributes combinedAttributes)
{
	super.render(renderable, combinedAttributes);
}
```

As you can see by default it will render the geometry once as intended, we will now render it one time per light

```java
public void render(final Renderable renderable, final Attributes combinedAttributes)
{
	boolean firstCall = true;
	for (final Light light : mainScreen.lights)
	{
    	light.applyToShader(program);
    	if (firstCall)
    	{
        	// Classic depth test
        	context.setDepthTest(GL20.GL_LEQUAL);
        	// Deactivate blending on first pass
        	context.setBlending(false, GL20.GL_ONE, GL20.GL_ONE);
        	super.render(renderable, combinedAttributes);
        	firstCall = false;
    	}
    	else
    	{
        	// We could use the classic depth test (less or equal)
// but strict equality works fine on next passes as
// depth buffer already contains our scene
        	context.setDepthTest(GL20.GL_EQUAL);
        	// Activate additive blending
        	context.setBlending(true, GL20.GL_ONE, GL20.GL_ONE);
        	// Render the mesh again
        	renderable.mesh.render(program, renderable.primitiveType, renderable.meshPartOffset, renderable.meshPartSize, false);
    	}
	}
}
```

You can refer to the comments to understand better, but basically what needs to be understood

* First pass is special, at this point the depth buffer is empty so vertex that should be hidden could still be drawn so we don't want blending, else we will get some weird results.
For example a vertex on the wall behind the monster might be drawn first even if it will not be visible later, then the monster vertex will be drawn on top. We just want the second vertex to be visible so we have to disable blending so that the one behind is overwritten.
* On next passes the depth buffer is already filled, and we draw the exact same geometry, so we know invisible vertex won't be drawn again. So we can just re enable blending, as we know it will now just blend whole shadow maps.

A simple additive blending is used (`GL20.GL_ONE, GL20.GL_ONE`), we could use other blending methods for better results, but we will stick to this one for this tutorial.

For example if one pixel has a brightness of 0.3 for one light and 0.4 for another light then in the shadow map it will be 0.3+0.4=0.7

Also the `applyToShader` functions in the `Light` classes should be adapted, there's no need to `begin()`/`end()` the program anymore

```java
@Override
public void applyToShader(final ShaderProgram sceneShaderProgram)
{
	//sceneShaderProgram.begin();
	...
	//sceneShaderProgram.end();
}
```

If we render the scene there should be something like that

<p align="center">[[/images/image_27.png|width=600px]]</p>

If you look closely there should be some shadows, but very few, it's because we add a default minimum brightness value in the shadow map (0.4) that gets blended (additive, so 0.8 minimum for 2 lights) and makes the scene a lot lighter than expected. We need to adapt the shaders, first in the shadow fragment shader

```glsl
if(lenDepthMap<lenToLight-0.005){
}else{
	intensity=0.5*(1.0-lenToLight);
}
```

And in the scene fragment shader

```glsl
finalColor.rgb*=(0.4+0.6*color.a);
```

You can adapt the 0.5 coefficient in the shadow shader, it just means that one shadow alone can not fully lighten a pixel. In a real environment this kind of property should be set through a uniform variable.

<p align="center">[[/images/image_28.png|width=600px]]</p>

##### Directional lights

Now that we can have multiple lights we should re-enable the directional light, first just add it to the light list

```java
lights.add(new DirectionalLight(this, new Vector3(33, 10, 3), new Vector3(-10, 0, 0)));
```

If you render the scene at this point you should just get some weird result as code is currently set to use cubemaps. So we will need to handle two different cases in the shadow shaders, and use a sampler2d or samplerCube accordingly.

In the `PointLight` class:

```java
public void applyToShader(final ShaderProgram sceneShaderProgram)
{
	final int textureNum = 2;
	depthMap.bind(textureNum);
	sceneShaderProgram.setUniformf("u_type", 2);
	sceneShaderProgram.setUniformi("u_depthMapCube", textureNum);
	sceneShaderProgram.setUniformf("u_cameraFar", camera.far);
	sceneShaderProgram.setUniformf("u_lightPosition", position);
}
```

And in the `DirectionalLight` class:

```java
public void applyToShader(final ShaderProgram sceneShaderProgram)
{
	final int textureNum = 3;
	depthMap.bind(textureNum);
	sceneShaderProgram.setUniformi("u_depthMapDir", textureNum);
	sceneShaderProgram.setUniformMatrix("u_lightTrans", camera.combined);
	sceneShaderProgram.setUniformf("u_cameraFar", camera.far);
	sceneShaderProgram.setUniformf("u_type", 1);
	sceneShaderProgram.setUniformf("u_lightPosition", position);
}
```

A new uniform needs to be created called `u_type` to distinguish the two cases, and the `u_depthMap` uniform is now split in two: `u_depthMapCube` and `u_depthMapDir`. The `textureNum` is also adapted in the `DirectionalLight` to avoid conflicts, theoretically in a real world program we should use the texture binder from LibGdx to manage these texture bindings.

And finally the shadow fragment shader becomes:

```glsl
uniform sampler2D u_depthMapDir;
uniform samplerCube u_depthMapCube;
uniform float u_cameraFar;
uniform vec3 u_lightPosition;
uniform float u_type;
varying vec4 v_position;
varying vec4 v_positionLightTrans;
void main()
{
	// Default is to not add any color
	float intensity=0.0;
	// Vector light-current position
	vec3 lightDirection=v_position.xyz-u_lightPosition;
	float lenToLight=length(lightDirection)/u_cameraFar;
	// By default assume shadow
	float lenDepthMap=-1.0;
    
	// Directional light, check if in field of view and get the depth
	if(u_type==1.0){
    	vec3 depth = (v_positionLightTrans.xyz / v_positionLightTrans.w)*0.5+0.5;
    	if (v_positionLightTrans.z>=0.0 && (depth.x >= 0.0) && (depth.x <= 1.0) && (depth.y >= 0.0) && (depth.y <= 1.0) ) {
        	lenDepthMap = texture2D(u_depthMapDir, depth.xy).a;
    	}
	}
	// Point light, just get the depth given light vector
	else if(u_type==2.0){
    		lenDepthMap = textureCube(u_depthMapCube, lightDirection).a;
	}
    
	// If not in shadow, add some light
	if(lenDepthMap<lenToLight-0.005){
	}else{
    		intensity=0.5*(1.0-lenToLight);
	}
    
	gl_FragColor 	= vec4(intensity);
}
```

Basically we just have two branches to calculate the `lenDepthMap` variable, the old one taken from the directional light part of this tutorial, and the cube map one we were using previously.

<p align="center">[[/images/image_29.png|width=600px]]</p><p align="center">[[/images/image_30.png|width=600px]]</p>

We now have two point lights and one directional light and everything seems fine.

***
### Caching lights and adding a moving light

#### Exercise

* Cache light depth map, update it only when necessary
* Create a point light at the top of the room (0, 30, 0) that moves in circle

#### Notes

* This is just an optimization part, we don't need to render the light framebuffers each frame but just when necessary (when the scene changes, which doesn't happen in our case, or when the light moves)
* The moving light is just a sub class of the `PointLight`, it just needs to move each frame.

#### Solution

##### Caching

Currently lights are rendered each frame, this is unnecessary and instead lights should be rendered only when the scene changes (if an object moves for example) or when the light itself moves. So we will just add a simple cache system, a variable to set when we want the light to be updated.

Update the `Light` class

```java
public boolean            	needsUpdate    	= true;
public abstract void act(float delta);
```

By default the variable is `true` as light needs to be rendered on creation. The `act` function has been added for later use (just use an empty implementation for now).

In the light `render` functions we need to check if render is necessary

```java
public void render(final ModelInstance modelInstance)
{
	if (!needsUpdate)
	{
    	return;
	}
	needsUpdate = false;
```

And finally we can update the `MainScreen` `act` function:

```java
public void act(final float delta)
{
	if (System.currentTimeMillis() - lastScreenShot > 1000 * 1 && Gdx.input.isKeyJustPressed(Keys.F2))
	{
    	takeScreenshots = true;
    	// Force an update on all lights, else the render function won't be called and no screenshot taken
    	for (final Light light : lights)
    	{
        	light.needsUpdate = true;
    	}
    	lastScreenShot = System.currentTimeMillis();
	}
	else
	{
    	takeScreenshots = false;
	}
	for (final Light light : lights)
	{
    	light.act(delta);
	}
...
```

We just force an update when taking a screenshot, else we could not get the shadow maps screenshots as the render function would not be called. And we also call the `act` functions of the light for later use.

If you execute the code the result should be exactly the same, except there should be a huge FPS improvement.

##### Moving light

To check if cache works we will create a new light at the top of scene, it should just move in circle. Create a new class called `MovingPointLight` that extends PointLight

```java
public class MovingPointLight extends PointLight
{
	public Vector3	originalPosition	= new Vector3();
	public float	angle            	= 0;
	public float	distance        	= 20f;
	public MovingPointLight(final MainScreen mainScreen, final Vector3 position)
	{
    	super(mainScreen, position);
    	originalPosition.set(position);
	}
	@Override
	public void act(final float delta)
	{
    	angle += delta / 1f;
    	position.set(originalPosition.x + MathUtils.cos(angle) * distance, originalPosition.y, originalPosition.z + MathUtils.sin(angle) * distance);
    	camera.position.set(position);
    	needsUpdate = true;
	}
}
```

And add it to the scene

```java
lights.add(new MovingPointLight(this, new Vector3(0f, 30.0f, 0f)));
```

And that's it, we now have a moving light


<p align="center">[[/images/image_31.gif|width=600px]]</p>
