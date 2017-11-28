In image processing, a blur is a widely used effect, typically to reduce image noise and reduce detail. The visual effect of this blurring technique is a smooth blur resembling that of viewing the image through a translucent screen, distinctly different from the bokeh effect produced by an out-of-focus lens or the shadow of an object under usual illumination.

Types of noise:

[[https://github.com/JonathanJumper/ParallelBlur/blob/master/Wiki/b_d_1.png|alt=Imagen]]

There are many algorithms to implement blur, one of them is called Gaussian Blur algorithm. It utilizes Gaussian distribution to process images.

This article is to introduce Gaussian Blur algorithm, you will find this a simple algorithm. In fact, it is a kind of data smoothing which can be used in many situations.

The so called blur can be understood as taking a pixel as the average value of its surrounding pixels.

[[https://github.com/JonathanJumper/ParallelBlur/blob/master/Wiki/b_d_2.png|alt=Imagen]]

On the above graph, 2 is the center point, the surrounding points are 1

[[https://github.com/JonathanJumper/ParallelBlur/blob/master/Wiki/b_d_3.png|alt=Imagen]]

The center point will take the average value of its surrounding points, it will be 1. From value perspective, it's a smoothing. On graphic, it's a blur effect. The center point will lose its detail.

[[https://github.com/JonathanJumper/ParallelBlur/blob/master/Wiki/b_d_5.png|alt=Imagen]]

The above are graphs of original, 3 pixels blur radius and 10 pixels blur radius. The bigger the blur radius, the more blur the picture is.

The question now is if every point will get the average value of surrounding points, then how should we allocate weight?

If we just use simple average, it's unreasonable, because images are continuous, the closer the points in distance, the closer the relationship between points. Hence the weighted average is more reasonable than simple average, the close the points in distance, the larger the weight.

[Referencia](https://www.pixelstech.net/article/1353768112-Gaussian-Blur-Algorithm)