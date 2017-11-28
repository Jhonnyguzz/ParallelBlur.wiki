
We declare a function that takes the thread_id as parameter, initialize the variables for our Image structure, and one for the offset as the Secuential Implementation

```C
void *blur_image(void *threadid) {

	int rows = image.rows;
	int cols = image.cols;
	
	//always radius less than protect, minimun value = 2
	int protect = radius + 1;
	
	int init;
	int final;

	long idthread = (long)threadid;
	int pass = floor(rows/NUM_THREADS);

	if(idthread == 0) {
		//initial thread
		init = protect;
		final = pass;
	}
	else if(idthread == NUM_THREADS - 1) {
		//final thread
		init = (idthread * pass) + 1;
		final = rows - protect;
	}else {
		init = (idthread * pass) + 1;
		final = init + pass - 1;
	}


	for (int i = init; i <= final; ++i)
	{
		for (int j = protect; j < image.cols - protect; ++j)
		{

			//(i+1,j) down
			//(i-1,j) top
			//(i,j+1) right
			//(i,j-1) left

			//RED
			blur.at<Vec3b>(i,j)[0] = (image.at<Vec3b>(i+radius,j)[0] + image.at<Vec3b>(i-radius,j)[0] + image.at<Vec3b>(i,j+radius)[0] + image.at<Vec3b>(i,j-radius)[0])/4;

			//GREEN
			blur.at<Vec3b>(i,j)[1] = (image.at<Vec3b>(i+radius,j)[1] + image.at<Vec3b>(i-radius,j)[1] + image.at<Vec3b>(i,j+radius)[1] + image.at<Vec3b>(i,j-radius)[1])/4;

			//BLUE
			blur.at<Vec3b>(i,j)[2] = (image.at<Vec3b>(i+radius,j)[2] + image.at<Vec3b>(i-radius,j)[2] + image.at<Vec3b>(i,j+radius)[2] + image.at<Vec3b>(i,j-radius)[2])/4;
		}
	}
} 
```

Now in the main, we read the image 

```C
char* imageName = argv[1];
image = cv::imread( imageName, cv::IMREAD_COLOR );
if( !image.data )
{
	perror("No image data \n");	
}
````

