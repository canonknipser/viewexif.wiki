
Currently, only a limited number of exif tags is supported. This is due to a limitation in the php exif library which can read only a small number of standard exif tags.
Following exif tags are supported:

- Date and time the image was taken, also translated to the user's timezone and preferred date/time-Format
- Focal length
- Shutter speed
- f-stop number
- ISO speed rating
- Flash information
- Maker (Manufacturer) and Model of the Camera
- Exposure program
- Exposure bias
- Metering mode
- GPS Data, transformed into a clickable link to the position using google maps

If a value is not present, it will not show up