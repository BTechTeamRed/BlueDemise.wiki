<a name="advanced-shader-template"></a>
# How to construct an advanced shader
<ol>
<li>You must use the .as file extension to extract the source for an advanced shader.</li>
<li>The advanced shader uses a custom syntax that gets merged with the default shaders
	in the background. The following is a template for the advanced shader syntax:</li>
<li>On the odd chance your variable type is a unique keyword (like sampler2D), check
	AdvancedShaderDistributor.h for VARIABLE_TYPES to ensure your keyword is supported.</li>
</ol>
	
<i>Example translated from TextureFill.vs and TextureFill.fs</i><br />
<b>Rules:</b>
<b>#1. Separate all comands by \n (enter). Do not continue code on the same line as tag commands ([]).</b>
<b>#2. Illegal syntax warning: Do not use [] characters in comments</b>
<b>#3. Vertex and fragment shader code must be separated using the [vertex] and [fragment] tags.</b>

Template:

<span style="color: black">[vertex]</span><br />
<span style="color: black">[layout]</span><br />
(location=0) in vec3 pos;<br />
(location=1) in vec2 vertexUV;<br />

<span style="color: black">[uniform]</span><br />
mat4 mvp;

<span style="color: black">[out]</span><br />
vec2 uv;

<span style="color: black">[main]</span><br />
gl_Position = mvp * vec4(pos, 1);
uv = vertexUV;

<span style="color: black">[fragment]</span><br />
<span style="color: black">[uniform]</span><br />
vec4 col;<br />
sampler2D myTextureSampler;

<span style="color: black">[in]</span><br />
vec2 uv;

<span style="color: black">[out]</span><br />
vec4 color;

<span style="color: black">[main]</span><br />
color = texture(myTextureSampler, uv).rgba * col;