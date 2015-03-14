## Part 3 : one point light

### Introduction

Point lights are like 6 directional lights with a FOV of 90° looking in all 6 directions. You could achieve a point light by using 6 directional lights and merging them but there is something easier: cube maps.

Basically a cube map is an object composed of 6 textures, one for each face of the cube. There is a specific frame buffer used to write a cube map: instead of rendering the scene 1 time and closing the frame buffer now the scene will be rendered 6 times to a specific side of the frame buffer cube map, each time changing the camera orientation.

### Creating frame buffer (cube map)

#### Exercise

* Create a new `Light` class (based on `DirectionalLight`)
* Place the light on the scene `(-25.5, 12.0, -26)` replacing the previous one
* Use `FrameBufferCubeMap` instead of `FrameBuffer`, render the scene to the 6 sides

#### Notes

* Don't forget to add a higher near for the light camera as the light will end up inside a sprite, so it needs to ignore geometry near itself
* The light must now render the scene 6 times, the frame buffer `begin(side,camera)` function must be called 1 time per side, the `end()` function should be called only once, at the end

#### Solution

First copy/paste the `DirectionalLight` class, and call it `PointLight`, it will be a good start. Replace the light on the scene by this one, placing it at the specified coordinates.

Remove all references to the direction variable for this class, they won't be used for a point light as this light emits in all directions.

If you render the scene at this point you should just have a small part of the scene lighten. At this point this is just a directional light pointing at the default direction.

<p align="center">[[/images/image_16.png|width=600px]]</p>

Change the FrameBuffer to `FrameBufferCubeMap`, instantiation is the same (except height isn't used as this is a square), but the render function changes as we need to render the scene 6 times (each side of the cube that will hold the final texture).

```java
public FrameBufferCubeMap	frameBuffer;
public Cubemap            	depthMap;
@Override
public void render(final ModelInstance modelInstance)
{
	if (frameBuffer == null)
	{
    		frameBuffer = new FrameBufferCubeMap(Format.RGBA8888, MainScreen.DEPTHMAPSIZE, true);
	}
	shaderProgram.begin();
	shaderProgram.setUniformf("u_cameraFar", camera.far);
	shaderProgram.setUniformf("u_lightPosition", camera.position);
	shaderProgram.end();
	for (int s = 0; s <= 5; s++)
	{
    	Cubemap.CubemapSide side = Cubemap.CubemapSide.values()[s];
    	frameBuffer.begin(side, camera);
    	Gdx.gl.glClearColor(0, 0, 0, 1);
    	Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT | GL20.GL_DEPTH_BUFFER_BIT);
    	modelBatch.begin(camera);
    	modelBatch.render(modelInstance);
    	modelBatch.end();
    	if (mainScreen.takeScreenshots)
    	{
       	ScreenshotFactory.saveScreenshot(frameBuffer.getWidth(), frameBuffer.getHeight(), "depthmapcube-" + ide);
   	}
	}
	frameBuffer.end();
	depthMap = frameBuffer.getColorBufferTexture();
}
```

We just go through the possible sides from `Cubemap.CubemapSide` beginning the frame buffer each time and rendering the scene. The `begin()` function takes care of positioning the camera accordingly. We need to call the `ScreenshotFactory` each time, we can't call it only once as it would just store the latest side being written.

If you render the scene it shouldn't do anything special, render could crash as texture type in the shader is not correct, in this case just comment out the `renderScene()` call, we just need screenshots of the frame buffer content.

One last thing to do is to adapt camera field of view, it needs to be set to 90° in order to get a perfect cube.

```java
camera = new PerspectiveCamera(90f, MainScreen.DEPTHMAPSIZE, MainScreen.DEPTHMAPSIZE);
```

If you take some screenshots you should get 6 of them, each displaying the depthmap from the light point of vue in all directions. Here they are combined in a single image (and rotated) :

<p align="center">[[/images/image_17.png|width=600px]]</p>

Just imagine applying this texture on a cube and placing yourself inside that cube you would see the whole scene.

You can see some of the light model geometry as the light is placed inside the light model itself, we will just adjust camera near to ignore this geometry while rendering the light depth map.

```java
@Override
public void init()
{
	super.init();
	camera = new PerspectiveCamera(90f, MainScreen.DEPTHMAPSIZE, MainScreen.DEPTHMAPSIZE);
	camera.near = 4f;
	camera.far = 70;
	camera.position.set(position);
	camera.update();
}
```

<p align="center">[[/images/image_18.png|width=600px]]</p>

This is better, we can still see some of the flame particle above, but it's not important

We now have a correct depth map to work with!

***
### Applying frame buffer

#### Exercise

* Replace the previous texture in the scene shader by the cube map

#### Notes

* Use `samplerCube` instead of `sampler2D` as the texture type in the shader
* To get a pixel from the cubemap use `textureCube(u_depthMap, lightDirection)`

#### Solution

We just have to work on the scene fragment shader here, the depthMap type must be changed from `sampler2D` to `samplerCube` as it is now a cube map texture, and to retrieve a pixel from this texture we need to use the `textureCube` function. This function takes a direction as a parameter, it is the vector `(current position, light position)`, the same one we were using previously to create the depth map (how convenient)

```glsl
uniform samplerCube u_depthMap;
void main()
{
	vec4 finalColor  = texture2D(u_diffuseTexture, v_texCoords0);
	finalColor.rgb   = finalColor.rgb*v_intensity;
	// Make sure the point is in the field of view of the light
	// and also that it is not behind it
	vec3 lightDirection=v_position.xyz-u_lightPosition;
	float lenToLight=length(lightDirection)/u_cameraFar;
	float lenDepthMap= textureCube(u_depthMap, lightDirection).a;
	// If can not be viewed by light > shadows
	if(lenDepthMap<lenToLight-0.005){
    		finalColor.rgb*=0.4;
	}else{
    	finalColor.rgb*=0.4+0.6*(1.0-lenToLight);
	}
    
	gl_FragColor 	= finalColor;    
}
```

We don't need to check if the point is in the camera's field of view as the light now emits in all directions, so the code is actually easier to understand.

<p align="center">[[/images/image_19.png|width=600px]]</p>

We now have our second light type, time to combine them now!
