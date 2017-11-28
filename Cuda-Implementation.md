Import libraries

```C
#include <cuda_runtime.h>
#include <opencv2/opencv.hpp>
```

Declare Cuda function
```C
__global__ void blurEffect(int *R, int *G, int *B, int *RED, int *GREEN, int *BLUE, int size, int rows, int cols, int kernel, int NTHREADS)
{
  int id = blockDim.x * blockIdx.x + threadIdx.x;

  //using just for "for loop"
  //int start = id*size/NTHREADS;
  //int end = (id+1)*size/NTHREADS;

  int tmp_red = 0;
  int tmp_green = 0;
  int tmp_blue = 0;

  if (id < size)
  {
    tmp_red = 0;
    tmp_green = 0;
    tmp_blue = 0;

    if ( (id-cols*kernel) > 0 ) {
      tmp_red += R[id-cols*kernel];
      tmp_green += G[id-cols*kernel];
      tmp_blue += B[id-cols*kernel];
    }

    if ( (id+cols*kernel) < size ) {
      tmp_red += R[id+cols*kernel];
      tmp_green += G[id+cols*kernel];
      tmp_blue += B[id+cols*kernel];
    }

    if ( id%cols == 0 ) {
      tmp_red += R[id+kernel];
      tmp_green += G[id+kernel];
      tmp_blue += B[id+kernel];
    }
    else if ( id%cols == cols-1 ) {
      tmp_red += R[id-kernel];
      tmp_green += G[id-kernel];
      tmp_blue += B[id-kernel];
    }
    else {
      tmp_red += R[id+kernel] + R[id-kernel];
      tmp_green += G[id+kernel] + G[id-kernel];
      tmp_blue += B[id+kernel]+ B[id-kernel];
    }

    RED[id] = tmp_red/4;
    GREEN[id] = tmp_green/4;
    BLUE[id] = tmp_blue/4;
  }

}
```

```C
void randomFill(int *V, int row, int col){
  for(int i=0 ; i<row ; i++){
    for(int j=0 ; j<col ; j++){
      V[i*col+j] = 0;
    }
  }
}
```

```C
void checkError(string s,cudaError_t err){
	if(err != cudaSuccess){
		std::cout<<s<<" "<<cudaGetErrorString(err)<<std::endl;
		exit(EXIT_FAILURE);
	}
}
```

Read the Image and create the one for the blur effect

```C
char* imageName = argv[1];
Mat image;
image = imread( imageName, IMREAD_COLOR );
if( !image.data )
{
  std::cout<<" No image data \n ";
  return -1;
}

Mat blur = image.clone();
```