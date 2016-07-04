**This section describes the most common types of damage Smart Image is able to fix:**

***

**Problem:** The image is too noisy.

**Solution:** Smart Image has a wide range of tools to fight this issue. The fastest ones are **Averaging** and **Gauss** filters in the "Simple noise reduction" section. More complex ones are Adaptive Averaging filter in "Adaptive noise reduction" section and Bilateral filter in the corresponding section.

**The image, processed with Bilateral filter:**

![](https://github.com/dive155/SmartImage/blob/master/readme/noise.png) 
![](https://github.com/dive155/SmartImage/blob/master/readme/noise_fixed.png)


***

**Problem:** The image is covered with black and white dots.

**Solution:** The best result in this case can be achieved by using **Median** filter in the "Simple noise reduction" section or **Adaptive median** filter in the "Adaptive noise reduction" section.

**The image, processed with Adaptive median filter:**

 
![](https://github.com/dive155/SmartImage/blob/master/readme/grains.png) ![](https://github.com/dive155/SmartImage/blob/master/readme/grains_fixed.png)

***

**Problem:** The image is too bright/dark.

**Solution:** Try adjusting the brightness by applying **Gamma-correction** from the "Curves" section.

**The image after Gamma-correction:** 

![](https://github.com/dive155/SmartImage/blob/master/readme/gamma.png)
 ![](https://github.com/dive155/SmartImage/blob/master/readme/gamma_fixed.png)

***

**Problem:** The contrast is too low.

**Solution:** Try **Histogram stretching** from the "Curves" section.

**The image after Histogram stretching:** 

![](https://github.com/dive155/SmartImage/blob/master/readme/contrast.png)
![](https://github.com/dive155/SmartImage/blob/master/readme/contrast_fixed.png)