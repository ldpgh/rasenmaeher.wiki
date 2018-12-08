# OpenCV Pipeline Sequence SMD i0805/m2012 
## ImageRead
- get the image from the camera
- color: RGB
- size: as specified by th camera in OpenPnp)

## ImageWriteDebug
- prefix: bv_source_ (default)
- suffix: .png (default)

## MaskCircle
- diameter: 200
- The chosen diameter is the same as picture size (assumed square picture). It cuts the corners, but keep the entire content in case of nozzle-tip rotation.

 