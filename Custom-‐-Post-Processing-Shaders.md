
Custom shaders or post-processing effects have the same API. You have to write a fragment shader and load it. I made them to be more or less compatible with each other. The only difference between a post-process shader and a normal shader is that the normal shader is also expected to take into account colors and texture coordinates. This is because when doing the post process, the entire screen and the entire texture will be used. So I made the redundant attributes for a post-process shader have default values, so you can use a normal shader for a post-processing effect.

This is a default post process shader, this means one that does nothing to the image:

```glsl

#version 130
precision highp float;

out vec4 color;
in vec2 v_positions; //the positions are in NDC [-1, 1], for a post process shader they will just be the entire screen
in vec2 v_texture; //the positions are in texture space, for a post process shader they will just be the entire texture
in vec4 v_color; //for a post process shader the color is just 1,1,1,1


uniform sampler2D u_sampler;

void main()
{
	//both ways work the same for a post processing shader
	//color = texture2D(u_sampler, (v_positions + vec2(1.f))/2.f).rgba;
	color = texture2D(u_sampler, v_texture).rgba;
}

```

## How does post-process work?

Right now, it is expected that the input is a texture the same size as the output frame buffer. So make sure that you set things correctly, if you, for example, use the flushPostProcess() method, make sure the renderer's dimensions match the output FBO by using flushPostProcess().

Ok so the idea is simple, once you draw your geometry in an FBO, then you use that FBO to draw that texture into another FBO or the main screen, but applying a post-processing shader. This is easy because my API has many methods to help you. You need to understand the mechanism tho. So be careful to initialize, resize, and clear your FBOs correctly, and also be careful, you can't read and write in an FBO at the same time. So if you want to apply multiple effects you need to ping-pong between 2 FBOs

Fortunately, you have the option to use a high-level API that does all of that for you. For advanced shaders, there are some lower-level methods that you can use but it is still simple to do if you understand the mechanism.

## Full example




