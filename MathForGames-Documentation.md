| Emmanuel Roberson|
| :---          	|
| s188038       	|
| Math for Games  |

## I. Requirements

1. Description of Problem

	- **Name**: Math Library

	- **Problem Statement**: 
    	-  Create a redistributable maths library for real-time applications.
	- **Problem Specifications**: 
    	- The maths operations should be in column-major order, using a right-handed coordinate system, with the following names of classes and functions to ensure that your code works correctly with the Unit Test Application.

2. Input Information
- N/A

3. Output Information
- N/A
   
4. User Interface Information
	- N/A

## II. Design

1. _System Architecture_

| Vector2
|:-----------
| - x_pos_: float
| - y_pos_: float
| + Vector2()
| + Vector2(float x, float y)
| + get_x(): float 
| + get_y(): float 
| + operator + (Vector2& rhs): Vector2 
| + operator - (Vector2& rhs): Vector2
| + operator * :(float rhs)Vector2
| + operator == (Vector2& rhs): bool 
| + operator != (Vector2& rhs): bool 
| + magnitude(): float 
| + normalise(): Vector2 
| + distance(Vector2 other): float 
| + dot(Vector2 other): float 
| + operator [](int index): float 
| + operator float* ();

| Vector3
|:------------
| - x_pos_: float 
| - y_pos_: float 
| - z_pos_: float 
| + Vector3()
| + Vector3(float x, float y, float z)
| + GetX(): float 
| + GetY(): float 
| + GetZ(): float 
| + operator + (Vector3& rhs): Vector3 
| + operator - (Vector3& rhs): Vector3 
| + operator * (float rhs): Vector3 
| + operator == (Vector3& rhs): bool 
| + operator != (Vector3& rhs): bool 
| + magnitude(): float 
| + normalise(): Vector3 
| + distance(Vector3 other): float  
| + dot(Vector3 other): float 
| + cross(Vector3 other): Vector3 
| + operator[] (int index): float& 
| + operator float* ()

| Vector4
|:------------
| - x_pos_: float
| - y_pos_: flaot
| - z_pos_: float
| - w_pos_: float
| + Vector4()
| + Vector4(float x, float y, float z, float w)
| + get_x(): float  
| + get_y(): float 
| + get_z(): float 
| + get_w(): float 
| + operator + (Vector4& rhs): Vector4 
| + operator - (Vector4& rhs): Vector4 
| + operator * (float rhs): Vector4 
| + operator == (Vector4& rhs): bool 
| + operator != (Vector4& rhs): bool 
| + magnitude(): float 
| + normalise(): Vector4 
| + cross(Vector4 other): Vector4 
| + distance(Vector4 other): float 
| + dot(Vector4 other): float 
| + operator[] (int index): float& 
| + operator float* ()

| Matrix3
|:------------
| - matrixData[3][3]: float  
| - identityMatrixData[3][3]: float 
| + Matrix3()
| + Matrix3(Vector3, Vector3, Vector3)
| + Matrix3(float, float, float, float, float, float,float, float, float)
| + operator* (Matrix3): Matrix3 
| + operator* (Vector3): Vector3 
| + operator float*()
| + operator[] (int): Vector3& 
| + setRotateX(float): void 
| + setRotateY(float): void 
| + setRotateZ(float): void 

| Matrix4
|:------------
| - matrixData[4][4]]: float  
| - identityMatrixData[4][4]: float 
| + Matrix4()
| + Matrix4(Vector4, Vector4, Vector4)
| + Matrix4(float, float, float, float, float, float,float, float, float)
| + operator* (Matrix4): Matrix4 
| + operator* (Vector4): Vector4 
| + operator float*()
| + operator[] (int): Vector4& 
| + setRotateX(float): void 
| + setRotateY(float): void 
| + setRotateZ(float): void 


1. _User Interface GIF_

- N/A

1. _Object Information_
 	- Class
    	-  **Name**: Vector2
        	-  Description: Holds an x, and y
        	- Base Class: N/A
        	- **Attributes**:
            	- Name: x_pos_
                	- Description: The x value
                	- Type: float
                	- Range of Acceptable Values: Any float
            	- Name: y_pos_
                	- Description: The y value 
                	- Type: float
                	- Range of Acceptable Values: Any float

        	- **Operations**:
            	- Prototype: get_y()
                	- Description: Returns the y value
                	- Pre-Condition: Vector2 is instantiated
                	- Post-Condition: y_pos_ is returned
                	- Visibility: Public

            	- Prototype:  get_x()
                	- Description: Returns the x value
                	- Pre-Condition:  Vector2 is instantiated
                	- Post-Condition: The x value is returned
                	- Visibility: Public

            	- Prototype: operator - (Vector2& rhs)
                	- Description: Returns the difference between two Vector2s
                	- Pre-Condition:  Vector2 is instantiated
                	- Post-Condition: Difference between 2 Vector2s is returned
                	- Visibility: Public

            	- Prototype: operator + (Vector2& rhs)
                	- Description: Returns the sum of two Vector2s
                	- Pre-Condition:  Vector2 is instantiated
                	- Post-Condition: The sum of two Vector2s is returned
                	- Visibility: Public

            	- Prototype: operator * (float rhs)
                	- Description: Returns a scaled Vector2
                	- Pre-Condition:  Vector2 is instantiated
                	- Post-Condition: A scaled Vector2 is returned
                	- Visibility: Public

            	- Prototype: operator == (Vector2& rhs)
                	- Description: Equality operator for two Vector2s
                	- Pre-Condition:  Vector2 is instantiated
                	- Post-Condition: A bool is returned based on both x and y values
                	- Visibility: Public

            	- Prototype: operator != (Vector2& rhs)
                	- Description: Inequality operator for two Vector2s
                	- Pre-Condition:  Vector2 is instantiated
                	- Post-Condition: A bool is returned based on both x and y values
                	- Visibility: Public

            	- Prototype: magnitude()
                	- Description: Returns the magnitude of a Vector2
                	- Pre-Condition:  Vector2 is instantiated
                	- Post-Condition: The magnitude of a Vector2 is returned
                	- Visibility: Public

            	- Prototype: float* ()
                	- Description: Float point casting operator
                	- Pre-Condition:  Vector2 is instantiated
                	- Post-Condition: A reference to x_pos_ and y_pos is returned
                	- Visibility: Public

            	- Prototype: normalise()
                	- Description: Normalizes the x and the y
                	- Pre-Condition:  Vector2 is instantiated
                	- Post-Condition: The x and y are normalized
                	- Visibility: Public

            	- Prototype: distance(Vector2 other)
                	- Description: Returns the distance between two vectors
                	- Pre-Condition:  Vector2 is instantiated
                	- Post-Condition: The distance between two vectors is returned
                	- Visibility: Public

            	- Prototype: dot(Vector2 other)
                	- Description: Returns dot product of two vectors
                	- Pre-Condition:  Vector2 is instantiated
                	- Post-Condition: Dot product of two vectors is returned
                	- Visibility: Public

            	- Prototype: operator [](int index)
                	- Description: Returns the x or the y
                	- Pre-Condition:  Vector2 is instantiated
                	- Post-Condition: Either the x or the y is returned
                	- Visibility: Public

            	- Prototype: Vector2()
                	- Description: Default constructor
                	- Pre-Condition: N/A
                	- Post-Condition: x_pos_ = 0, y_pos_ = 0
                	- Visibility: Public
  
            	- Prototype: Vector2(float x, float y)
                	- Description: Custom constructor
                	- Pre-Condition: N/A
                	- Post-Condition: x_pos_ = x, y_pos_ = y
                	- Visibility: Public

    	-  **Name**: Vector3
        	-  Description: Holds an x, y, and z
        	- Base Class: N/A
        	- **Attributes**:
            	- Name: x_pos_
                	- Description: The x value
                	- Type: float
                	- Range of Acceptable Values: Any float
            	- Name: y_pos_
                	- Description: The y value 
                	- Type: float
                	- Range of Acceptable Values: Any float
            	- Name: z_pos_
                	- Description: The z value 
                	- Type: float
                	- Range of Acceptable Values: Any float

        	- **Operations**:
            	- Prototype: GetY()
                	- Description: Returns the y value
                	- Pre-Condition: Vector3 is instantiated
                	- Post-Condition: y_pos_ is returned
                	- Visibility: Public

            	- Prototype: GetX()
                	- Description: Returns the x value
                	- Pre-Condition:  Vector3 is instantiated
                	- Post-Condition: The x value is returned
                	- Visibility: Public

            	- Prototype: GetZ()
                	- Description: Returns the z value
                	- Pre-Condition:  Vector3 is instantiated
                	- Post-Condition: The z value is returned
                	- Visibility: Public

            	- Prototype: operator - (Vector3& rhs)
                	- Description: Returns the difference between two Vector3s
                	- Pre-Condition:  Vector3 is instantiated
                	- Post-Condition: Difference between 2 Vector3s is returned
                	- Visibility: Public

            	- Prototype: operator + (Vector3& rhs)
                    - Description: Returns the sum of two Vector3s
                    - Pre-Condition:  Vector3 is instantiated
                    - Post-Condition: The sum of two Vector3s is returned
                    - Visibility: Public

                - Prototype: operator * (float rhs)
                    - Description: Returns a scaled Vector3
                    - Pre-Condition:  Vector3 is instantiated
                    - Post-Condition: A scaled Vector3 is returned
                    - Visibility: Public

                - Prototype: operator == (Vector3& rhs)
                    - Description: Equality operator for two Vector3s
                    - Pre-Condition:  Vector3 is instantiated
                    - Post-Condition: A bool is returned based on x, y, and z values
                    - Visibility: Public

                - Prototype: operator != (Vector3& rhs)
                    - Description: Inequality operator for two Vector3s
                    - Pre-Condition:  Vector3 is instantiated
                    - Post-Condition: A bool is returned based on x, y, and z values
                    - Visibility: Public

                - Prototype: magnitude()
                    - Description: Returns the magnitude of a vector
                    - Pre-Condition:  Vector3 is instantiated
                    - Post-Condition: The magnitude is returned
                    - Visibility: Public

                - Prototype: float* ()
                    - Description: Float pointer asting operator for Vector3
                    - Pre-Condition:  Vector3 is instantiated
                    - Post-Condition: A float pointing to the beginning of the vector is returned
                    - Visibility: Public

                - Prototype: normalise()
                    - Description: Normalizes the x, y, and z values
                    - Pre-Condition:  Vector3 is instantiated
                    - Post-Condition: The x, y, z are normalized
                    - Visibility: Public

                - Prototype: distance(Vector3 other)
                    - Description: Returns the distance between two vectors
                    - Pre-Condition:  Vector3 is instantiated
                    - Post-Condition: The distance between two vectors is returned
                    - Visibility: Public

                - Prototype: dot(Vector3 other)
                    - Description: Returns dot product of two vectors
                    - Pre-Condition:  Vector3 is instantiated
                    - Post-Condition: Dot product of two vectors is returned
                    - Visibility: Public

                - Prototype: operator [](int index)
                    - Description: Returns the x, y, z or w
                    - Pre-Condition:  Vector3 is instantiated
                    - Post-Condition: Either the x, y, or z is returned
                    - Visibility: Public

                - Prototype: Vector3()
                    - Description: Default constructor
                    - Pre-Condition: N/A
                    - Post-Condition: x_pos_ = 0, y_pos_ = 0, z_pos_ = 0
                    - Visibility: Public
  
                - Prototype: Vector3(float x, float y, float z)
                    - Description: Custom constructor
                    - Pre-Condition: N/A
                    - Post-Condition: x_pos_ = x, y_pos_ = y, z_pos_ = z
                    - Visibility: Public

                - Prototype: cross(Vector3 other)
                    - Description: Returns the cross product between two vectors
                    - Pre-Condition: Vector3 is instantiated
                    - Post-Condition: The cross product is returned
                    - Visibility: Public
        -  **Name**: Vector4
           -  Description: Holds an x, y, z and w
           - Base Class: N/A
           - **Attributes**:
               - Name: x_pos_
                   - Description: The x value
                   - Type: float
                   - Range of Acceptable Values: Any float
               - Name: y_pos_
                   - Description: The y value
                   - Type: float
                   - Range of Acceptable Values: Any float
               - Name: z_pos_
                   - Description: The z value
                   - Type: float
                   - Range of Acceptable Values: Any float
               - Name: w_pos_
                   - Description: The w value
                   - Type: float
                   - Range of Acceptable Values: Any float

           - **Operations**:
               - Prototype: get_y()
                   - Description: Returns the y value
                   - Pre-Condition: Vector4 is instantiated
                   - Post-Condition: y_pos_ is returned
                   - Visibility: Public

               - Prototype: get_x()
                   - Description: Returns the x value
                   - Pre-Condition:  Vector4 is instantiated
                   - Post-Condition: The x value is returned
                   - Visibility: Public

               - Prototype: get_z()
                   - Description: Returns the z value
                   - Pre-Condition:  Vector4 is instantiated
               - Prototype: get_w()
                   - Description: Returns the z value
                   - Pre-Condition:  Vector4 is instantiated
                   - Post-Condition: The z value is returned
                   - Visibility: Public

               - Prototype: operator - (Vector4& rhs)
                   - Description: Returns the difference between two Vector4s
                   - Pre-Condition:  Vector4 is instantiated
                   - Post-Condition: Difference between 2 Vector4s is returned
                   - Visibility: Public

               - Prototype: operator + (Vector4& rhs)
                   - Description: Returns the sum of two Vector4s
                   - Pre-Condition:  Vector4 is instantiated
                   - Post-Condition: The sum of two Vector4s is returned
                   - Visibility: Public

               - Prototype: operator * (float rhs)
                   - Description: Returns a scaled Vector4
                   - Pre-Condition:  Vector4 is instantiated
                   - Post-Condition: A scaled Vector4 is returned
                   - Visibility: Public

               - Prototype: operator == (Vector4& rhs)
                   - Description: Equality operator for two Vector4s
                   - Pre-Condition:  Vector4 is instantiated
                   - Post-Condition: A bool is returned based on both x, y, z, and w values
                   - Visibility: Public

               - Prototype: operator != (Vector4& rhs)
                   - Description: Inequality operator for two Vector4s
                   - Pre-Condition:  Vector4 is instantiated
                   - Post-Condition: A bool is returned based on x, y, z, and w values
                   - Visibility: Public

               - Prototype: magnitude()
                   - Description: Returns the magnitude of a Vector4
                   - Pre-Condition:  Vector4 is instantiated
                   - Post-Condition: The magnitude of a Vector4 is returned
                   - Visibility: Public
               - Prototype: float* ()
                   - Description: Float pointer casting operator
                   - Pre-Condition:  Vector4 is instantiated
                   - Post-Condition: A float pointer pointing to the beginning of the vector is returned
                   - Visibility: Public

               - Prototype: normalise()
                   - Description: Normalizes the x,y,z, and w values
                   - Pre-Condition:  Vector4 is instantiated
                   - Post-Condition: The x, y, z, and w are normalized
                   - Visibility: Public

               - Prototype: distance(Vector4 other)
                   - Description: Returns the distance between two vectors
                   - Pre-Condition:  Vector4 is instantiated
                   - Post-Condition: The distance between two vectors is returned
                   - Visibility: Public

               - Prototype: dot(Vector4 other)
                   - Description: Returns dot product of two vectors
                   - Pre-Condition:  Vector4 is instantiated
                   - Post-Condition: Dot product of two vectors is returned
                   - Visibility: Public

               - Prototype: operator [](int index)
                   - Description: Returns the x, y, z, or w
                   - Pre-Condition:  Vector4 is instantiated
                   - Post-Condition: Either the x, y, z, or w is returned                   - Visibility: Public

               - Prototype: Vector4()
                   - Description: Default constructor
                   - Pre-Condition: N/A
                   - Post-Condition: x_pos_ = 0, y_pos_ = 0, z_pos_ = 0, w_pos_ = 0
                   - Visibility: Public
                - Prototype: Vector4(float x, float y, float z, float w)
                   - Description: Custom constructor
                   - Pre-Condition: N/A
                   - Post-Condition: x_pos_ = x, y_pos_ = y, z_pos_ = z, 
                   - Visibility: Public

               - Prototype: cross(Vector4 other)
                   - Description: Returns the cross product between two vectors
                   - Pre-Condition: Vector4 is instantiated
                   - Post-Condition: The cross product is returned

      -  **Name**: Matrix3
           -  Description: Holds the data for a 3 x 3 matrix
           - Base Class: N/A
           - **Attributes**:
                - Name: matrixData
                   - Description: 2D array holding the values in the matrix
                   - Type: float array
                   - Range of Acceptable Values: Any float

                - Name: identityMatrixData
                   - Description: 2D array holding the identity values of the matrix
                   - Type: float array
                   - Range of Acceptable Values: Any float

           - **Operations**:
               - Prototype: Matrix3()
                   - Description: Default constructor
                   - Pre-Condition: N/A
                   - Post-Condition: matrixData and identityMatrixData are set to a default identity
                   - Visibility: 

               - Prototype: Matrix3(Vector3, Vector3, Vector3)
                   - Description: Custom constructor
                   - Pre-Condition: N/A
                   - Post-Condition: The colums in madrixData and identityMatrixData are set to each vector in the argument
                   - Visibility: Public

               - Prototype: Matrix3(float, float, float,
			float, float, float,
			float, float, float)
                   - Description: Custom constructor
                   - Pre-Condition: N/A
                   - Post-Condition: Each index value in matrixData and identityMatrixData is set to an argument
                   - Visibility:  Public

               - Prototype: operator* (Matrix3)
                   - Description: Multiplication for two matrices
                   - Pre-Condition: A Matrix3 is instantiated
                   - Post-Condition: The product of two matrices is returned
                   - Visibility:  Public

               - Prototype: operator* (Vector3)
                   - Description: Multiplication for a matrix and a vector
                   - Pre-Condition: A Matrix3 is instantiated
                   - Post-Condition: The product between a matrix and a vector is returned
                   - Visibility:  Public

               - Prototype: operator float*()
                   - Description: Float pointer casting operator
                   - Pre-Condition: A Matrix3 is instantiated
                   - Post-Condition: The reference to matrixData is returned
                   - Visibility:  Public

               - Prototype: operator[] (int)
                   - Description: Index operator
                   - Pre-Condition: A Matrix3 is instantiated
                   - Post-Condition: A vector is returned
                   - Visibility:  Public

               - Prototype: setRotateX(float)
                   - Description: Rotates matrixData on the x axis
                   - Pre-Condition: A Matrix3 is instantiated
                   - Post-Condition: matrixData is rotated by the argument
                   - Visibility:  Public

               - Prototype: setRotateY(float)
                   - Description: Rotates matrixData on the y axis
                   - Pre-Condition: A Matrix3 is instantiated
                   - Post-Condition: matrixData is rotated by the argument
                   - Visibility:  Public

               - Prototype: setRotateZ(float)
                   - Description: Rotates matrixData on the z axis
                   - Pre-Condition: A Matrix3 is instantiated
                   - Post-Condition: matrixData is rotated by the argument
                   - Visibility:  Public

     -  **Name**: Matrix4
          -  Description: Holds the data for a 4 x 4 matrix
          - Base Class: N/A
          - **Attributes**:
               - Name: matrixData
                  - Description: 2D array holding the values in the matrix
                  - Type: float array
                  - Range of Acceptable Values: Any float

               - Name: identityMatrixData
                  - Description: 2D array holding the identity values of the matrix
                  - Type: float array
                  - Range of Acceptable Values: Any float

          - **Operations**:
              - Prototype: Matrix4()
                  - Description: Default constructor
                  - Pre-Condition: N/A
                  - Post-Condition: matrixData and identityMatrixData are set to a default identity
                  - Visibility:

              - Prototype: Matrix4(Vector4, Vector4, Vector4, Vector4)
                  - Description: Custom constructor
                  - Pre-Condition: N/A
                  - Post-Condition: The colums in madrixData and identityMatrixData are set to each vector in the argument
                  - Visibility: Public

              - Prototype: Matrix4(float, float, float, float,
 float, float, float, float,
 float,float, float, float,
float, float, float, float)
                  - Description: Custom constructor
                  - Pre-Condition: N/A
                  - Post-Condition: Each index value in matrixData and identityMatrixData is set to an argument
                  - Visibility:  Public

              - Prototype: operator* (Matrix4)
                  - Description: Multiplication for two matrices
                  - Pre-Condition: A Matrix4 is instantiated
                  - Post-Condition: The product of two matrices is returned
                  - Visibility:  Public

              - Prototype: operator* (Vector4)
                  - Description: Multiplication for a matrix and a vector
                  - Pre-Condition: A Matrix4 is instantiated
                  - Post-Condition: The product between a matrix and a vector is returned
                  - Visibility:  Public

              - Prototype: operator float*()
                  - Description: Float pointer casting operator
                  - Pre-Condition: A Matrix4 is instantiated
                  - Post-Condition: The reference to matrixData is returned
                  - Visibility:  Public

              - Prototype: operator[] (int)
                  - Description: Index operator
                  - Pre-Condition: A Matrix4 is instantiated
                  - Post-Condition: A vector is returned
                  - Visibility:  Public

              - Prototype: setRotateX(float)
                  - Description: Rotates matrixData on the x axis
                  - Pre-Condition: A Matrix4 is instantiated
                  - Post-Condition: matrixData is rotated by the argument
                  - Visibility:  Public

              - Prototype: setRotateY(float)
                  - Description: Rotates matrixData on the y axis
                  - Pre-Condition: A Matrix4 is instantiated
                  - Post-Condition: matrixData is rotated by the argument
                  - Visibility:  Public

              - Prototype: setRotateZ(float)
                  - Description: Rotates matrixData on the z axis
                  - Pre-Condition: A Matrix4 is instantiated
                  - Post-Condition: matrixData is rotated by the argument
                  - Visibility:  Public




## III Implementation Documentation

**Vector2.h**
```c++
#pragma once

class Vector2
{
public:

	//default constructor that sets all values to 0.0
	Vector2();

	//custom constructor that sets x, y values
	Vector2(float x, float y);

	// returns the x or y values
	float get_x();
	float get_y();

	//addition and subtraction of Vector2s
	Vector2 operator + (Vector2& rhs);
	Vector2 operator - (Vector2& rhs);

	//scaling Vector2s
	Vector2 operator * (float rhs);
	
	//comparing Vector2s
	bool operator == (Vector2& rhs);
	bool operator != (Vector2& rhs);

	//returns the magnitude of this Vector2
	float magnitude();

	//normalizes this Vector2
	Vector2 normalise();

	//distance between two points
	float distance(Vector2 other);

	//dot product
	float dot(Vector2 other);

	//index of the vector, where the first value is at index 0
	float operator [](int index);

	// casting the vector as a float pointer
	operator float* ();

private:

	//x position and y position
	float x_pos_;
	float y_pos_;

};

Vector2 operator * (float, Vector2);
```
**Vector2.cpp**
```c++
#include "Vector2.h"
#include "cmath"

Vector2::Vector2()
{
	x_pos_, y_pos_ = 0.0f;
}

Vector2::Vector2(float x, float y)
{
	x_pos_ = x;
	y_pos_ = y;
}

float Vector2::get_x()
{
	return x_pos_;
}

float Vector2::get_y()
{
	return y_pos_;
}

Vector2 Vector2::operator+(Vector2 & rhs)
{
	return Vector2( x_pos_ + rhs.x_pos_,
					y_pos_ + rhs.y_pos_);
}

Vector2 Vector2::operator-(Vector2 & rhs)
{
	Vector2 temp = Vector2(x_pos_ - rhs.x_pos_, y_pos_ - rhs.y_pos_);
	return temp;
}

Vector2 Vector2::operator*(float rhs)
{
	x_pos_ *= rhs;
	y_pos_ *= rhs;

	return *this;
}

bool Vector2::operator==(Vector2& rhs)
{
	return (x_pos_ == rhs.x_pos_ && 
			y_pos_ == rhs.y_pos_);
}

bool Vector2::operator!=(Vector2& rhs)
{
	return (x_pos_ != rhs.x_pos_ ||
			y_pos_ != rhs.y_pos_);
}

float Vector2::magnitude()
{
	return sqrt((x_pos_*x_pos_) + (y_pos_*y_pos_));
}

Vector2 Vector2::normalise()
{
	float mag = magnitude();
	x_pos_ /= mag;
	y_pos_ /= mag;

	return *this;
}

float Vector2::distance(Vector2 other)
{
	return (*this - other).magnitude();
}

float Vector2::dot(Vector2 other)
{
	return (x_pos_ * other.x_pos_ + y_pos_ * other.y_pos_);
}

float Vector2::operator[](int index)
{
	switch (index)
	{
	case 0:
		return x_pos_;
	case 1:
		return y_pos_;
	default:
		return 0.0;
	}
}

Vector2::operator float*()
{

	float temp[2] = { x_pos_, y_pos_ };

	return &temp[0];

}

Vector2 operator*(float lhs, Vector2 rhs)
{
	return rhs * lhs;
```
**Vector3.h**
```c++
#pragma once

class Vector3
{
public:

	//default constructor that sets all values to 0.0
	Vector3();

	//custom constructor that sets x, y, z
	Vector3(float x, float y, float z);

	float GetX();
	float GetY();
	float GetZ();

	// addition and subtraction of vector3s
	Vector3 operator + (Vector3& rhs);
	Vector3 operator - (Vector3& rhs);

	//scaling vector3s
	Vector3 operator * (float rhs);

	// comparison operations for vector3s
	bool operator == (Vector3& rhs);
	bool operator != (Vector3& rhs);

	//returns the magnitude of this Vector3
	float magnitude();

	//normalizes this Vector3
	Vector3 normalise();

	//Distance between two points
	float distance(Vector3 other);

	//dot product
	float dot(Vector3 other);

	//cross product
	Vector3 cross(Vector3 other);

	//index of the vector, where the first value is at index 0
	float& operator[] (int index);

	// overloaded casting as a float*
	operator float* ();

private:

	//x position, y position, and z position
	float x_pos_;
	float y_pos_;
	float z_pos_;

};

Vector3 operator * (float, Vector3);
```
**Vector3.cpp**
```c++
#include "Vector3.h"
#include <cmath>

Vector3::Vector3()
{
	x_pos_, y_pos_, z_pos_ = 0.0f;
}

Vector3::Vector3(float x, float y, float z)
{
	x_pos_ = x;
	y_pos_ = y;
	z_pos_ = z;
}

float Vector3::GetX()
{
	return x_pos_;
}

float Vector3::GetY()
{
	return y_pos_;
}

float Vector3::GetZ()
{
	return z_pos_;
}

Vector3 Vector3::operator+(Vector3& rhs)
{
	return Vector3( x_pos_ += rhs.x_pos_,
					y_pos_ += rhs.y_pos_,
					z_pos_ += rhs.z_pos_);
}

Vector3 Vector3::operator-(Vector3& rhs)
{
	return Vector3( x_pos_ -= rhs.x_pos_,
					y_pos_ -= rhs.y_pos_,
					z_pos_ -= rhs.z_pos_);
}

Vector3 Vector3::operator*(float rhs)
{
	x_pos_ *= rhs;
	y_pos_ *= rhs;
	z_pos_ *= rhs;

	return *this;
}

bool Vector3::operator==(Vector3& rhs)
{
	return (x_pos_ == rhs.x_pos_ &&
			y_pos_ == rhs.y_pos_ &&
			z_pos_ == rhs.z_pos_);
}

bool Vector3::operator!=(Vector3& rhs)
{
	return (x_pos_ != rhs.x_pos_ ||
			y_pos_ != rhs.y_pos_ ||
			z_pos_ != rhs.z_pos_);
}

float Vector3::magnitude()
{
	return sqrt((x_pos_*x_pos_) + 
				(y_pos_*y_pos_) + 
				(z_pos_*z_pos_));
}

Vector3 Vector3::normalise()
{
	float mag = magnitude();
	x_pos_ /= mag;
	y_pos_ /= mag;
	z_pos_ /= mag;

	return *this;
}

float Vector3::distance(Vector3 other)
{
	return (*this - other).magnitude();
}

float Vector3::dot(Vector3 other)
{
	return (x_pos_ * other.x_pos_ + 
			y_pos_ * other.y_pos_ + 
			z_pos_ * other.z_pos_);
}

Vector3 Vector3::cross(Vector3 other)
{
	return Vector3(y_pos_ * other.z_pos_ - z_pos_ * other.y_pos_,
				   z_pos_ * other.x_pos_ - x_pos_ * other.z_pos_,
				   x_pos_ * other.y_pos_ - y_pos_ * other.x_pos_);
}

float& Vector3::operator[](int index)
{
	//this is in case an index is passed in that is beyond the number vectors indexes
	float zero = 0.0;

	switch (index)
	{
	case 0:
		return x_pos_;
	case 1:
		return y_pos_;
	case 2:
		return z_pos_;
	default:
		return zero;
	}
}

Vector3::operator float*()
{
	float temp[3] = { x_pos_, y_pos_, z_pos_ };

	return &temp[0];
}

Vector3 operator*(float lhs, Vector3 rhs)
{
	return rhs * lhs;
}
```
**Vector4.h**
```c++
#pragma once
class Vector4
{
public:

	//default constructor that sets all values to 0.0
	Vector4();

	//custom constructor that sets x, y, z, w
	Vector4(float x, float y, float z, float w);

	// returns the x, y, z, or w values
	float get_x();
	float get_y();
	float get_z();
	float get_w();

	// addition and subtraction of vector4s
	Vector4 operator + (Vector4& rhs);
	Vector4 operator - (Vector4& rhs);

	//scaling vector4s
	Vector4 operator * (float rhs);

	// comparison operations for vector4s
	bool operator == (Vector4& rhs);
	bool operator != (Vector4& rhs);

	//returns the magnitude of this Vector4
	float magnitude();

	//normalizes this Vector4
	Vector4 normalise();

	//cross product
	Vector4 cross(Vector4 other);

	//distance between this and the argument Vector4
	float distance(Vector4 other);

	//returns dot product of this and the argument Vector4
	float dot(Vector4 other);

	//index of the vector, where the first value is at index 0
	float& operator[] (int index);

	//overloaded casting operator as a float*
	operator float* ();

private:

	//    x       y       z       w       positions
	float x_pos_, y_pos_, z_pos_, w_pos_;

};

Vector4 operator * (float, Vector4);

```
**Vector4.cpp**
```c++
#include "Vector4.h"
#include "cmath"

Vector4::Vector4()
{
	x_pos_, y_pos_, z_pos_, w_pos_ = 0.0f;
}

Vector4::Vector4(float x, float y, float z, float w)
{
	x_pos_ = x;
	y_pos_ = y;
	z_pos_ = z;
	w_pos_ = w;
}

float Vector4::get_x()
{
	return x_pos_;
}

float Vector4::get_y()
{
	return y_pos_;
}

float Vector4::get_z()
{
	return z_pos_;
}

float Vector4::get_w()
{
	return w_pos_;
}

Vector4 Vector4::operator+(Vector4 & rhs)
{
	return Vector4( x_pos_ + rhs.x_pos_,
					y_pos_ + rhs.y_pos_,
					z_pos_ + rhs.z_pos_, 
					w_pos_ + rhs.w_pos_);
}

Vector4 Vector4::operator-(Vector4 & rhs)
{
	return Vector4( x_pos_ - rhs.x_pos_,
					y_pos_ - rhs.y_pos_,
					z_pos_ - rhs.z_pos_, 
					w_pos_ - rhs.w_pos_);
}

Vector4 Vector4::operator*(float rhs)
{
	x_pos_ *= rhs;
	y_pos_ *= rhs;
	z_pos_ *= rhs;
	w_pos_ *= rhs;

	return *this;
}

bool Vector4::operator==(Vector4& rhs)
{
	return (x_pos_ == rhs.x_pos_ &&
			y_pos_ == rhs.y_pos_ &&
			z_pos_ == rhs.z_pos_ &&
			w_pos_ == rhs.w_pos_);
}

bool Vector4::operator!=(Vector4& rhs)
{
	return (x_pos_ != rhs.x_pos_ ||
			y_pos_ != rhs.y_pos_ ||
			z_pos_ != rhs.z_pos_ ||
			w_pos_ != rhs.w_pos_);
}

float Vector4::magnitude()
{
	return sqrt((x_pos_*x_pos_) + 
				(y_pos_*y_pos_) +
				(z_pos_*z_pos_) + 
				(w_pos_*w_pos_));
}

Vector4 Vector4::normalise()
{
	float mag = magnitude();
	x_pos_ /= mag;
	y_pos_ /= mag;

	return *this;
}

Vector4 Vector4::cross(Vector4 other)
{
	return Vector4( y_pos_ * other.z_pos_ - z_pos_ * other.y_pos_,
					z_pos_ * other.x_pos_ - x_pos_ * other.z_pos_,
					x_pos_ * other.y_pos_ - y_pos_ * other.x_pos_,
					0.0);
}

float Vector4::distance(Vector4 other)
{
	return (*this - other).magnitude();
}

float Vector4::dot(Vector4 other)
{
	return (x_pos_ * other.x_pos_ + 
			y_pos_ * other.y_pos_ +
			z_pos_ * other.z_pos_ +
			w_pos_ * other.w_pos_);
}

float& Vector4::operator[](int index)
{
	//this is in case an index is passed in that is beyond the number vectors indexes
	float zero = 0.0;

	switch (index)
	{
	case 0:
		return x_pos_;
	case 1:
		return y_pos_;
	case 2:
		return z_pos_;
	case 3:
		return w_pos_;
	default:
		return zero;
	}
}

Vector4::operator float*()
{
	float temp[4] = { x_pos_, y_pos_, z_pos_, w_pos_ };

	return &temp[0];
}

Vector4 operator*(float lhs, Vector4 rhs)
{
	return rhs * lhs;
}

```
**Matrix3.h**
```c++
#pragma once
#include "Vector3.h"

class Matrix3
{

public:

	Matrix3();
	Matrix3(Vector3, Vector3, Vector3);
	//Matrix3(int, int, int,
	//		int, int, int,
	//		int, int, int);
	Matrix3(float, float, float,
			float, float, float,
			float, float, float);

	Matrix3 operator* (Matrix3);
	Vector3 operator* (Vector3);

	operator float*();

	Vector3& operator[] (int);

	//rotates this matrix by x, y, z axis
	void setRotateX(float);
	void setRotateY(float);
	void setRotateZ(float);

private:

	//this represent the  values in the matrix
	float matrixData[3][3];

	//identity of this matrix
	float identityMatrixData[3][3];

};

```
**Matrix3.cpp**
```c++
#include "Matrix3.h"
#include <cmath>

Matrix3::Matrix3()
{
	for (int i = 0; i < 3; i++)
	{
		for (int j = 0; j < 3; j++)
		{
			matrixData[i][j] = 0.0;
			identityMatrixData[i][j] = 0.0;
		}
	}
}

Matrix3::Matrix3(Vector3 x_vec, Vector3 y_vec, Vector3 z_vec)
{

	for (int i = 0; i < 3; i++)
	{
		matrixData[i][0] = x_vec[i];
		identityMatrixData[i][0] = x_vec[i];
	}

	for (int i = 0; i < 3; i++)
	{
		matrixData[i][1] = y_vec[i];
		identityMatrixData[i][0] = y_vec[i];
	}

	for (int i = 0; i < 3; i++)
	{
		matrixData[i][2] = z_vec[i];
		identityMatrixData[i][0] = z_vec[i];
	}

}

//Matrix3::Matrix3(int xx, int xy, int xz, int yx, int yy, int yz, int zx, int zy, int zz)
//{
//	int* iter = &xx;
//
//	for (int i = 0; i < 3; i++)
//	{
//		for (int j = 0; j < 3; j++)
//		{
//			matrixData[i][j] = *iter;
//			identityMatrixData[i][j] = *iter++;
//		}
//	}
//}

Matrix3::Matrix3(float xx, float xy, float xz, float yx, float yy, float yz, float zx, float zy, float zz)
{
	float* iter = &xx;

	for (int i = 0; i < 3; i++)
	{
		for (int j = 0; j < 3; j++)
		{
			matrixData[i][j] = *iter;
			identityMatrixData[i][j] = *iter++;
		}
	}
}

//𝐶𝑐𝑟 = 𝐴.0𝑟 𝐵.𝑐0 + 𝐴.1𝑟 𝐵.𝑐1 + 𝐴.2𝑟 𝐵.𝑐2
Matrix3 Matrix3::operator*(Matrix3 other) 
{
	Matrix3 result;

	for (int r = 0; r < 3; r++)
	{
		for (int c = 0; c < 3; c++)
		{
			result.matrixData[c][r] =
				matrixData[0][r] * other.matrixData[c][0] +
				matrixData[1][r] * other.matrixData[c][1] +
				matrixData[2][r] * other.matrixData[c][2];
										
		}
	}

	return result;
}

//Cr = M.0r V.r + M.1r V.r + M.2r V.r
Vector3 Matrix3::operator*( Vector3 vec)
{
	Vector3 result;

	for (int r = 0; r < 3; r++)
	{
		result[r] = matrixData[0][r] * vec[r] +
					matrixData[1][r] * vec[r] +
					matrixData[2][r] * vec[r];
	}

	return result;
}

Matrix3::operator float*()
{
	return matrixData[0];
}

Vector3& Matrix3::operator[]( int) 
{
	Vector3 vec3 = Vector3( matrixData[0][0],
							matrixData[1][0],
							matrixData[2][0]);

	return vec3;
}

void Matrix3::setRotateX(float radians)
{
	Matrix3 x_rotation_matrix = Matrix3(cos(radians), sin(radians), 0.0, -sin(radians), cos(radians), 0.0, 0.0, 0.0, 1.0);

	for (int r = 0; r < 3; r++)
	{
		for (int c = 0; c < 3; c++)
		{
			matrixData[c][r] =
				identityMatrixData[0][r] * x_rotation_matrix.matrixData[c][0] +
				identityMatrixData[1][r] * x_rotation_matrix.matrixData[c][1] +
				identityMatrixData[2][r] * x_rotation_matrix.matrixData[c][2];
		}
	}
}

void Matrix3::setRotateY(float radians)
{
	Matrix3 y_rotation_matrix = Matrix3(cos(radians), 0.0, -sin(radians), 0.0, 1.0, 0.0, sin(0), 0.0, cos(radians));

	for (int r = 0; r < 3; r++)
	{
		for (int c = 0; c < 3; c++)
		{
			matrixData[c][r] =
				identityMatrixData[0][r] * y_rotation_matrix.matrixData[c][0] +
				identityMatrixData[1][r] * y_rotation_matrix.matrixData[c][1] +
				identityMatrixData[2][r] * y_rotation_matrix.matrixData[c][2];
		}
	}
}

void Matrix3::setRotateZ(float radians)
{
	Matrix3 z_rotation_matrix = Matrix3(1.0, 0.0, 0.0, 0.0, cos(radians), sin(radians), 0.0, -sin(radians), cos(radians));
	
	for (int r = 0; r < 3; r++)
	{
		for (int c = 0; c < 3; c++)
		{
			matrixData[c][r] =
			identityMatrixData[0][r] * z_rotation_matrix.matrixData[c][0] +
			identityMatrixData[1][r] * z_rotation_matrix.matrixData[c][1] +
			identityMatrixData[2][r] * z_rotation_matrix.matrixData[c][2];
		}
	}
}
```
**Matrix4.h**
```c++
#pragma once
#include "Vector4.h"

class Matrix4
{

public:

	Matrix4();
	Matrix4(Vector4, Vector4, Vector4, Vector4);

	Matrix4(float, float, float, float, 
			float, float, float, float, 
			float, float, float, float, 
			float, float, float, float);

	Matrix4 operator* (Matrix4);
	Vector4 operator* (Vector4);

	Vector4& operator[] (int);
	
	operator float*();

	// rotates this matrix by x, y, or z axis, argument in radians
	void setRotateX(float);
	void setRotateY(float);
	void setRotateZ(float);

private:

	//this represent the the values in the matrix
	float matrixData[4][4];

	//identity matrix values
	float identityMatrixData[4][4];

};

```
**Matrix4.cpp**
```c++
#include "Matrix4.h"
#include "cmath"

Matrix4::Matrix4()
{
	for (int i = 0; i < 4; i++)
	{
		for (int j = 0; j < 4; j++)
		{
			matrixData[i][j] = 0.0;
			identityMatrixData[i][j] = 0.0;
		}
	}
}

Matrix4::Matrix4(Vector4 x_vec, Vector4 y_vec, Vector4 z_vec, Vector4 w_vec)
{
	for (int i = 0; i < 4; i++)
	{
		matrixData[i][0] = x_vec[i];
		identityMatrixData[i][0] = x_vec[i];
	}

	for (int i = 0; i < 4; i++)
	{
		matrixData[i][1] = y_vec[i];
		identityMatrixData[i][1] = y_vec[i];
	}

	for (int i = 0; i < 4; i++)
	{
		matrixData[i][2] = z_vec[i];
		identityMatrixData[i][2] = z_vec[i];
	}

	for (int i = 0; i < 4; i++)
	{
		matrixData[i][3] = z_vec[i];
		identityMatrixData[i][3] = z_vec[i];
	}
}

Matrix4::Matrix4(float xx, float xy, float xz, float xw, float yx, float yy, float yz, float yw, float zx, float zy, float zz, float zw, float wx, float wy, float wz, float ww)
{
	float* iter = &xx;

	for (int i = 0; i < 4; i++)
	{
		for (int j = 0; j < 4; j++)
		{
			matrixData[i][j] = *iter;
			identityMatrixData[i][j] = *iter++;
		}
	}
}

Matrix4 Matrix4::operator*(Matrix4 other)
{
	Matrix4 result;

	for (int r = 0; r < 4; r++)
	{
		for (int c = 0; c < 4; c++)
		{
			result.matrixData[c][r] =
				matrixData[0][r] * other.matrixData[c][0] +
				matrixData[1][r] * other.matrixData[c][1] +
				matrixData[2][r] * other.matrixData[c][2] +
				matrixData[3][r] * other.matrixData[c][3];
		}
	}

	return result;
}

Vector4 Matrix4::operator*(Vector4 vec)
{
	Vector4 result;

	for (int r = 0; r < 4; r++)
	{
		result[r] = matrixData[0][r] * vec[r] +
					matrixData[1][r] * vec[r] +
					matrixData[2][r] * vec[r] +
					matrixData[3][r] * vec[r];
	}

	return result;
}

Vector4& Matrix4::operator[](int)
{
	Vector4 vec4 = Vector4( matrixData[0][0],
							matrixData[1][0],
							matrixData[2][0],
							matrixData[3][0]);

	return vec4;
}

Matrix4::operator float*()
{
	return matrixData[0];
}

void Matrix4::setRotateX(float radians)
{
	Matrix4 x_rotation_matrix = Matrix4(1.0f, 0.0, 0.0, 0.0, 0.0, cos(radians), sin(radians), 0.0, 0.0, -sin(radians), cos(radians), 0.0, 0.0, 0.0, 0.0, 1.0);

	for (int r = 0; r < 4; r++)
	{
		for (int c = 0; c < 4; c++)
		{
			matrixData[c][r] =
			identityMatrixData[0][r] * x_rotation_matrix.matrixData[c][0] +
			identityMatrixData[1][r] * x_rotation_matrix.matrixData[c][1] +
			identityMatrixData[2][r] * x_rotation_matrix.matrixData[c][2] +
			identityMatrixData[3][r] * x_rotation_matrix.matrixData[c][3];
		}
	}
}

void Matrix4::setRotateY(float radians)
{
	Matrix4 y_rotation_matrix = Matrix4(cos(radians), 0.0, -sin(radians), 0.0, 0.0, 1.0, 0.0, 0.0, sin(radians), 0.0, cos(radians), 0.0, 0.0, 0.0, 0.0, 1.0);

	for (int r = 0; r < 4; r++)
	{
		for (int c = 0; c < 4; c++)
		{
			matrixData[c][r] =
				identityMatrixData[0][r] * y_rotation_matrix.matrixData[c][0] +
				identityMatrixData[1][r] * y_rotation_matrix.matrixData[c][1] +
				identityMatrixData[2][r] * y_rotation_matrix.matrixData[c][2] +
				identityMatrixData[3][r] * y_rotation_matrix.matrixData[c][3];
		}
	}
}

void Matrix4::setRotateZ(float radians)
{
	Matrix4 z_rotation_matrix = Matrix4(cos(radians), sin(radians), 0.0, 0.0, -sin(radians), cos(radians), 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0);

	for (int r = 0; r < 4; r++)
	{
		for (int c = 0; c < 4; c++)
		{
			matrixData[c][r] =
				identityMatrixData[0][r] * z_rotation_matrix.matrixData[c][0] +
				identityMatrixData[1][r] * z_rotation_matrix.matrixData[c][1] +
				identityMatrixData[2][r] * z_rotation_matrix.matrixData[c][2] +
				identityMatrixData[3][r] * z_rotation_matrix.matrixData[c][3];
		}
	}
}
```