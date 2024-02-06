## The Texture class

The texture class has only one member and it is the OpenGL texture ID. Think of it like a pointer to a GPU resource. So you can safely copy it around, it is just an unsigned int. You just have to be careful to call the clear method only once.

- id: the OpenglId.
- GetSize: returns the size (note, it asks OpenGL for the size so it is not extremely fast. Don't avoid it but certainly don't call it 10000 times if possible.
- createFromBuffer: creates the texture from a buffer of pixels.
- createFromFileData: creates the texture from a file data (you can load a .jpg file for example and pass the data to this method)
- loadFromFile: loads a texture from a file from you.
- create1PxSquare: creates a 1by1 white texture. You can specify the color if you want.
- createFromFileDataWithPixelPadding and loadFromFileWithPixelPadding are explained in the texture atlas section.

Note that the pixelated parameter means Nearest Neighbour filtering or Linear filtering.

---
**Note that you have to call cleanup to clear the GPU data!!!**
---

## Texture atlases

A texture atlas is basically multiple textures into a single texture. This library allows you to specify the uv coordinates to sample your texture form when rendering a texture. I have however 2 helper classes to more easily use a texture atlas: 
TextureAtlas and TextureAtlasPadding. I also have just function versions of those classes: computeTextureAtlas and computeTextureAtlasWithPadding.

The first one is simple: TextureAtlas. xCount and yCount specify the number of cells in your texture. Than by typing .get(x,y,flip) you get the desired cell that you want. Example:

We will use this sprites:

![example](https://github.com/meemknight/photos/blob/master/sprites.png)

```cpp

//load the texture
gl2d::Texture textureAtlas(RESOURCES_PATH "sprites.png");

//prepare the atlas
gl2d::TextureAtlas atlas(12, 12);

//...

//render
renderer.renderRectangle({100,100,100,100}, textureAtlas, Colors_White, {}, 0, atlas.get(0, 2));

```


Result:

![result](https://github.com/meemknight/photos/blob/master/example3.jpg)


## Better Texture atlases

Now texture atlases have a problem. If 2 neighboring elements are glued together it is possible for the pixels of the neighbor to leak into your element like this:

![result](https://github.com/meemknight/photos/blob/master/example4.jpg)

Note that this happens when the 2 neighbors are glued together. So If you have a space in your textures it is ok. So for the sprite that I am using here this is not necessary.

To solve this problem, I created the loadFromFileWithPixelPadding and TextureAtlasPadding class that automatically loads your atlas and adds pixel padding to your elements. So, you need to load a texture with a ...WithPixelPadding method and use the TextureAtlasPadding to get the atlas element.

blockSize: means the size of an atlas element in pixels

Also, TextureAtlasPadding takes the full texture size in pixels as a bonus parameter.

The API will probably change in the future for more consistency.

```cpp
gl2d::Texture textureAtlas;
textureAtlas.loadFromFileWithPixelPadding(RESOURCES_PATH "sprites.png", 80); //the character is 80 pixels in size
gl2d::TextureAtlasPadding atlas(12, 12, textureAtlas.GetSize().x, textureAtlas.GetSize().y);

renderer.renderRectangle({100,100,100,100}, textureAtlas, Colors_White, {}, 0, atlas.get(0, 2));
```

The result is the same as above.

## 9 Patches


9 Patches are used for UI and basically cut your texture in a way that allows for it to be resized while keeping the border not stretched. You should use 'render9Patch2' because 'render9Patch' is an old implementation. The inner_texture_coords parameter specifies where to cut the texture (the inner rect). The inner rect will be stretched while the outer rects will be drawn repeatedly.

```cpp
renderer.renderRectangle({50,50,100,100}, button);

renderer.render9Patch2({50,160,100,190}, Colors_White,
	{}, 0, button, GL2D_DefaultTextureCoords, {0.2,0.8,0.8,0.2});

renderer.render9Patch2({200, 50, 100, 300}, Colors_White, 
	{}, 0, button, GL2D_DefaultTextureCoords, {0.2,0.8,0.8,0.2});

renderer.render9Patch2({400, 150, 300, 100}, Colors_White, 
	{}, 0, button, GL2D_DefaultTextureCoords, {0.2,0.8,0.8,0.2});
```

![](https://github.com/meemknight/photos/blob/master/example8.jpg)


