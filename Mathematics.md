If there is *one single thing* any NGen Developer is going to need to know, it is how to interface with the mathematics library used in NGen. There are two main components of this library, [Vector](https://github.com/MrNex/NGen/wiki/Vector) and [Matrix](https://github.com/MrNex/NGen/wiki/Matrix). Both are used for a myriad of things, the applications of these structures are endless. And they both share a common layout.

## The Structure
The definition of a [Vector](https://github.com/MrNex/NGen/wiki/Vector) is as such:


      typedef struct Vector
      {
	      int dimension;
	      float* components;
      }Vector;


The definition of a [Matrix](https://github.com/MrNex/NGen/wiki/Matrix) is as such:


      typedef struct Matrix
      {
	      int numRows;
	      int numColumns;
	      float* components;
      }Matrix;

Both structures are very similar. They are both some array of numbers with a large number of useful functions you can execute on them. The difference is, a matrix requires a bit more metadata, as on an abstract level the matrix is divided into rows and columns, rather than being simply a collection of linearly independent values as the vector is.