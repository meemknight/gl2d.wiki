## Font

In order to render text you need a font file (.ttf file).
Loading is easy, you can just load it from a file.

```cpp
gl2d::Font f(RESOURCES_PATH "roboto_black.ttf");

//or
f.createFromFile(filePath);
```

Or you can read the file yourself and give it to your font.

```cpp
gl2d::Font f;
f.createFromTTF(data, sizeOfData);
```

Now you can render text!

## Functions

- renderText renders text

