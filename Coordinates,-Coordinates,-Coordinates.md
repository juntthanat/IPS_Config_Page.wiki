- To put it simply, the coordinate systems we have is f*cked up.
# Canvas Coordinate and Unified Coordinate
- Currently, we employ **2** coordinate systems: The *canvas coordinate system* and the *unified coordinate system*.
- The *canvas coordinate system* is the default coordinate system used by the HTML canvas
- The *unified coordinate system* is the unified coordinate system to be used all across our project (mobile, web, database, etc...)

- The *unified coordinate system*'s origin is at the center of the image, while the *canvas coordinate system*'s origin is at the top left corner of the canvas, as per the HTML canvas standard.
- The way we convert between these two coordinate system is by using this formula:

## Unified to Canvas
```
canvasX = floor(unifiedX) + canvasCenterX
canvasY = (-1 * floor(canvasY)) + canvasCenterY
```

## Canvas to Unified
```
unifiedX = canvasX - canvasCenterX
unifiedY = -1 * (canvasY - canvasCenterY)
```

# The Big Problem: Image Scaling
- However, life isn't that easy.
- Due to screen size constraints, we must scale our images before rendering them to the user.
- On the Config Page, this is achieved by using CSS, and on the app, this is achieved by the automatic image scaling of Flutter.
- Therefore, even if we tell the system to move a dot by 1 pixel on both systems, they might not be able to achieve the same result.
- Thus, we have to scale the coordinates with respect to the true image size before using them.

## Coordinate Scaling on the Config Page
- To do this, we use the *scaleCoordsToTrueCoords(x, y)* function, which is defined as follows:
```javascript
function scaleCoordsToTrueCoords(x, y) {
  const img = mapRef.current;
  const renderedWidth  = img.clientWidth;
  const renderedHeight = img.clientHeight;

  const trueWidth  = trueMapImage.width;
  const trueHeight = trueMapImage.height;

  const widthScale  = trueWidth / renderedWidth;
  const heightScale = trueHeight / renderedHeight;

  return {
    x: x * widthScale,
    y: y * heightScale,
  };
}
```

- The coordinates we obtain from this function, assuming that we pass in **unified coordinates** as the parameters, can be considered the **scaled unified coordinates**, which shall be used and processed by the back-end and the mobile application.

## Coordinate Scaling on the Application
- Unlike in the Config Page, instead of scaling **unified coordinates** -> **scaled unified coordinates**, we shall be doing the **opposite** here.
- To do that, we use the **ImageRatioMapper** class, defined as follows:
```dart
class ImageRatioMapper {
  // TODO: Find a way to use requests or something
  static const trueWidth = 2760.0;
  static const trueHeight = 5228.0;

  static double getHeightPixel(double unscaledMapPixel, Image asset) {
    double renderedHeight = asset.height!;
    double heightScaleRatio = trueHeight / renderedHeight;
    
    return unscaledMapPixel / heightScaleRatio;
  }
  
  static double getWidthPixel(double unscaledMapPixel, Image asset) {
    double renderedWidth = asset.width!;   
    double widthScaleRatio = trueWidth / renderedWidth;

    return unscaledMapPixel / widthScaleRatio;
  }
}
```
**NOTE**: Currently, this class only works when we use it with the 8th floor map, which has the dimension of 2760 x 5228 px.
- The reason hard-coded value is used is because it is quite difficult to retrieve the true image size in Flutter.

# TODO: Geo Coordinates, because life ain't easy
- However, due to a tiny little reason called the *real world*, we also need to factor in the *Geographical Coordinates*.
- This is how I plan to do it:
## Config Page
- **Canvas Coords** -> **Geo Coords**
- Origin at Top Left
```javascript
function scaleCanvasCoordsToGeoCoords(x, y) {
  // ASSUMTION: FLOOR = 8
  const floor = floors[1];
  const geoWidth  = floor.geoLength;
  const geoHeight = floor.geoWidth;

  const canvas = fgCanvasRef.current;
  const canvasWidth  = canvas.width;
  const canvasHeight = canvas.height;

  const widthScale  = canvasWidth / geoWidth;
  const heightScale = canvasHeight / geoHeight;

  return {
    x: x / widthScale,
    y: y / heightScale
  }
}
```

## App
```
Geo Coords -> Scaled Unified Coords
```
