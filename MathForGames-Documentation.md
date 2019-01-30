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

| 
|:-----------
| 
| 

|
|:------------
|
|

2. _User Interface GIF_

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
                    - Description: 
                    - Pre-Condition:  Vector3 is instantiated
                    - Post-Condition: 
                    - Visibility: Public

                - Prototype: float* ()
                    - Description: 
                    - Pre-Condition:  Vector3 is instantiated
                    - Post-Condition: 
                    - Visibility: Public

                - Prototype: normalise()
                    - Description: Normalizes the x and the y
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
                    - Description: Returns the x or the y
                    - Pre-Condition:  Vector3 is instantiated
                    - Post-Condition: Either the x or the y is returned
                    - Visibility: Public

                - Prototype: Vector3()
                    - Description: Default constructor
                    - Pre-Condition: N/A
                    - Post-Condition: x_pos_ = 0, y_pos_ = 0
                    - Visibility: Public
  
                - Prototype: Vector3(float x, float y)
                    - Description: Custom constructor
                    - Pre-Condition: N/A
                    - Post-Condition: x_pos_ = x, y_pos_ = y
                    - Visibility: Public



## III Implementation Documentation

**Filename**
```c++
//file code goes here
```
