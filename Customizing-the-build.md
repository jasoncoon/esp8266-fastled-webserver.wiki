
This example shows how to modify the "ESP Thing" build, whether
building in Arduino or using PlatformIO.  By default, the
"ESP Thing" is configured with six parallel outputs, with
50 pixels connected to each output.

For illustrative purposes, this page will modify the number
of pixels attached to each of the outputs.  Because the intent
is to educate, a unique prime number will be used for each output.

# Configuration In Arduino

In the Arduino environment, you simply edit config.h as follows:

https://github.com/jasoncoon/esp8266-fastled-webserver/blob/b1dd8e9938eca5a93f8d11b1a8bf0389d653b3e6/esp8266-fastled-webserver/config.h#L27-L28

You would replace line 28 with the following contents:

```c++
    #define PRODUCT_ESP8266_THING   // select the product to build
    #define NUM_PIXELS 72           // Total number of pixels on all ports
    #define PIXELS_ON_DATA_PIN_1 5  // Let's put a prime number of pixels on each data pin...
    #define PIXELS_ON_DATA_PIN_2 7
    #define PIXELS_ON_DATA_PIN_3 11
    #define PIXELS_ON_DATA_PIN_4 13
    #define PIXELS_ON_DATA_PIN_5 17
    #define PIXELS_ON_DATA_PIN_6 19
    // add other changes as you'd like
    // see "./include/configs/product/product_template.h"
    // for documentation on the various configuration
    // options.
```



# Configuration In PlatformIO

PlatformIO allows you to add custom build environments
via the file `platformio_override.ini`.  Just create it
in the root of the depot, with the following contents:

```ini

[env:custom_esp_thing_older]
platform = ${common.platform_default}
platform_packages = ${common.platform_packages}
lib_deps = ${esp8266.lib_deps}
board = d1_mini
board_build.ldscript = ${common.ldscript_4m1m}
build_unflags = ${common.build_unflags}
build_flags =
	${common.build_flags_esp8266}
	-D PRODUCT_ESP8266_THING
	-D NUM_PIXELS=72
	-D PIXELS_ON_DATA_PIN_1=5
	-D PIXELS_ON_DATA_PIN_2=7
	-D PIXELS_ON_DATA_PIN_3=11
	-D PIXELS_ON_DATA_PIN_4=13
	-D PIXELS_ON_DATA_PIN_5=17
	-D PIXELS_ON_DATA_PIN_6=19
```

Then, manually refresh the PlatformIO project list:
![image](https://user-images.githubusercontent.com/740168/143660983-8e1cdef4-720f-4b2c-bc15-6647e470903b.png)

That's all.  Your custom build environment will appear, and expanding it will give you the same options to build / upload file system / etc.

An example [`platform_override.ini`](https://github.com/jasoncoon/esp8266-fastled-webserver/blob/05637ca89085c05b6e7e50ab1de9b17b9ff699b2/platformio_override_example.ini) is checked in.

# Where do I find configuration for ...?

The list of "products" that have predefined behavior can be found in [`config.h`](https://github.com/jasoncoon/esp8266-fastled-webserver/blob/05637ca89085c05b6e7e50ab1de9b17b9ff699b2/esp8266-fastled-webserver/config.h#L28-L39).

Documentation for supported `#define` values can be found in [`include/configs/product/template.h`](https://github.com/jasoncoon/esp8266-fastled-webserver/blob/05637ca89085c05b6e7e50ab1de9b17b9ff699b2/esp8266-fastled-webserver/include/configs/product/product_template.h).

You can review the defaults that are in use for "ESP Thing" in its
product specific config file at [`include/configs/product/esp8266_thing.h`](https://github.com/jasoncoon/esp8266-fastled-webserver/blob/05637ca89085c05b6e7e50ab1de9b17b9ff699b2/esp8266-fastled-webserver/include/configs/product/esp8266_thing.h).


