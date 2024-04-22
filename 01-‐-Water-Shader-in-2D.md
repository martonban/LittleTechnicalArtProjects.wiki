# Water Shader in 2D (Godot 3.5)
In this post I'll expplain how I did this 2D water shader. This is a tutorial based project.

<h2>Tiling Texture</h2>
UV mapping is really important thing to do if we want to create responsible shaders. That's why we have to do the normalization. For example if someone has a different ascect ratio monitor, and we are not normalizing it, our shader will break. But in this case not just that. We use shaders to tile a texture. Why do we do this?<br>
Textures most of the time is just a simple image like this:<br><br>
<img src = "https://github.com/martonban/GraphicsDemos/blob/master/Pictures/WaterShader/water_diffuse.png?raw=true"></img>
<br>
Most of the time if we texture someting we use the texture multiple time. Like this:<br><br>
<img src = "https://github.com/martonban/GraphicsDemos/blob/master/Pictures/WaterShader/Tiling%20TextureShow.png?raw=true"></img><br>

This is not neutral in computer graphics that's why we have to do ourselves. It's not that complicated let's see the code:

```
shader_type canvas_item;

uniform vec2 tiled_factor = vec2(5.0, 5.0);

void fragment() {
	vec2 tiled_uvs = UV  * tiled_factor;
	COLOR = texture(TEXTURE, tiled_uvs);
}
```
This is a fregment shader. Multiple types of shaders are existing like pixel, vertex, geometry, tessellation even ray tracing shaders too. 



```
shader_type canvas_item;

uniform float aspect_ratio = 0.5;
uniform vec2 tiled_factor = vec2(5.0, 5.0);

void fragment() {
	vec2 tiled_uvs = UV  * tiled_factor;
	tiled_uvs.y *= aspect_ratio;
	
	COLOR = texture(TEXTURE, tiled_uvs);
}
```


```
shader_type canvas_item;

uniform float aspect_ratio = 0.5;
uniform vec2 tiled_factor = vec2(5.0, 5.0);

// Waves Controll
uniform vec2 offsetScale = vec2(2.0, 2.0);

uniform float wavesAmplitude = 0.05;

uniform float speed = 1.0f;


void fragment() {
	vec2 tiled_uvs = UV  * tiled_factor;
	tiled_uvs.y *= aspect_ratio;
	
	// Displace texture
	vec2 waves_uv_offset;
	waves_uv_offset.x = cos((TIME * speed) + (tiled_uvs.x + tiled_uvs.y) * offsetScale.x);
	waves_uv_offset.y = sin((TIME * speed) + (tiled_uvs.y + tiled_uvs.x) * offsetScale.y);
	
	// For Debugging
	//COLOR = vec4(waves_uv_offset / 0.05, 0.0f, 1.0f);
	
	COLOR = texture(TEXTURE, tiled_uvs + waves_uv_offset * wavesAmplitude);
}
```


<h2>Resources</h2>
If you want to know more about those topics I touched in this post:
<ul>
    <li><a href="https://www.youtube.com/watch?v=xoyk_A0RSpI&list=PLhqJJNjsQ7KHqNMYmTwtsYTeTrqrRP_fP&index=1">Tutorial Series</a></li>
    <li><a href="https://en.wikipedia.org/wiki/Shader">Shaders</a></li>
    <li><a href="https://www.khronos.org/opengl/wiki/Fragment_Shader">Fragment Shader</a></li>
	    
</ul>