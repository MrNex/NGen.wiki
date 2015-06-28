# Mathematics
If there is *one single thing* any NGen Developer is going to need to know, it is how to interface with the mathematics library used in NGen. There are two main components of this library, Vector and Matrix. Both are used for a myriad of things, the applications of these structures are endless. And they both share a common layout.

## The Structure
The definition of a vector is as such:

'''
  ///
  //A Vector consists of an array of components,
  //And a dimension, or number of components.
  typedef struct Vector
  {
	  int dimension;
	  float* components;
  }Vector;
'''

The definition of a Matrix is as such:

'''
  typedef struct Matrix
  {
	  int numRows;
	  int numColumns;

	  float* components;
  }Matrix;
'''