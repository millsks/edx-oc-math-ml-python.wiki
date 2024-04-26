# Lesson 1
## Slope and Intercept

Linear equations describe lines on a graph. The x-intercept is where the line crosses the x-axis, and the y-intercept is where it crosses the y-axis. To find these points, we set either x or y to 0 in the equation. The slope of the line is how much it goes up or down as we move along it. We can use two points on the line to calculate this slope. The equation can be rearranged into slope-intercept form, which includes all the information needed to draw the line.

- x-intercept: the coordinates where the line crosses the x-axis
- y-intercept: the coordinates where the line crosses the y-axis
- The value of y at the x-intercept is 0
- The value of x at the y-intercept is 0
- To calculate the x-intercept solve the equation for x with y=0
- To calculate the y-intercept solve the equation for y with x=0
- The slope of a line is calculated as the change of y divided by the change in x
- slope = m
- slope-intercept = y=mx+b
- m = $\frac{\delta y}{\delta x}$
- Calculate the delta by taking two points on the line and subtracting the x and y values
- m = $\frac{y_1-y_2}{x_2-x_1}$
  

<img src="https://github.com/millsks/edx-oc-math-ml-python/assets/35641675/9a96e2a1-648e-4b7d-8c80-e9787848057f" width="50%" />

## Systems of Equations
x = apples
y = oranges

Each apple is 5 cents
Each orange is 15 cents

x + y = 9
5x + 15y = 75


Using a graphing calculator we can determine that the intersection of the two lines gives us the correct answer.  In this case the two lines cross at (6,3).  This means that we bought 6 apples and 3 oranges.

We can also use the elminiation method.  We would just need to manipulate one of the equations in order to eliminiate  one of the terms.

For example if we wanted to eliminate the x term in the two equations we would multiple everything by -5 in the first equation.

```
-5*(x + y) = 9*-5
-5x + -5y = -45
5x + 15y = 75
10y = 30
y = 3
```

```
x + y = 9
x + 3 = 9
x = 6
```

```
5x + 15(3) = 75
5x + 45 = 75
5x = 30
x = 6
```

# Lesson 2
## Exponentials, Radicals, and Logarithms
- Exponents: Any number raised by a specific value.
``` math
3 \times 3 \times 3 = 27 = 3^3
```

- Radicals (Roots): The number multiplied with itself to get the root. A caveat being the number can only be positive.
``` math
\sqrt{16} = 4
```

- Logarithms: a function that calculates the power needed to change one number to another. It can also be thought of as the inverse of the exponential function.  The equation $`4^x = 16`$ can also be written as $`log_4(16)`$.
``` math
4^x = log_4(16) = 2
```
- Common logarithm: exponential of the number in base 10 written with just log. So $`log(1000)`$ is the same thing as $`log_10(1000)`$
- Natural log: exponention of a number for base _e_, where e is a constant with the approximate value _2.718_. The natural log is sometimes written shorthand as _ln_. $` log_e(64) = ln(64) = 4.1589`$

### Rules for working with exponential values
1. When we add or subtract terms of the same power, we just need to add and/or subtract the coefficients. $`x^2 + 3x^2 = 4x^2`$
1. To multiply exponentials, just multiply the coefficients as you normally would, and then add the exponents. $`2x^3 \times 4x^2 = 8x^5`$
1. To divide exponentials it is the opposite of multiplication. You will divide the coefficients and subtract the exponents. $`6x^5 \div 3x^2 = 2x^3`$

## Polynomials
- Polynomials (_many terms_) - an expression that contains constants, variables with coefficients, and exponentials with a positive exponents.
- The term can be combined using any arithmetic operation other than division by a variable.
- Polynomials are expressed in "standard form".
  - Exponentials first order from highest to lowest exponent
  - Non-exponential variables
  - Constants
- Be sure to carry over the preceding sign for a term when reordering.
- $`6 + 4x - 3x^2`$ can be rewritten in standard form as $`-3x^2 + 4x + 6`$.

### Polynomial Operations
1. Addition/Subtraction - add or subtract the like terms
    - exponents with exponents
    - non-exponent variables with non-exponent variables
    - constants with constants

2. Multiplication - multiply each term in in the first expression with each term in the second expression.
   ![image](https://github.com/millsks/edx-oc-math-ml-python/assets/35641675/2bb01c0c-c8d9-4553-a7e6-5fa1ae1f57ca)

3. Division
     - Simple - divide the polynomial by a single term expression (_monomial_) and convert each term into a fraction followed by simplification to determine the answer.<br/>
      ![image](https://github.com/millsks/edx-oc-math-ml-python/assets/35641675/9d4116d7-1959-408e-9a75-4121c14c0021)
     - Complex - use long division.<br/>
       ![image](https://github.com/millsks/edx-oc-math-ml-python/assets/35641675/37bd6441-6d44-4c89-91c7-3afc018c27c2)

## Factorization
Factorization is the process of restating an expression as the product of multiple expressions

```
1 x 6 = 6
2 x 3 = 6
```
```
1 x 12 = 12
2 x 6 = 12
3 x 4 = 12
```

### Greatest Common Factor (GCF)
The GCF refers to the largest number that is a factor of two or more numbers. For example, when looking at the factors of 6 and 15 you will find that 3 is the largest number that both 6 and 15 have in common. So we say that 3 is the GCF for 6 and 15.

| $`6`$ | $`15`$ | GCF |
|-------|--------|-----|
| 1     | 1      |     |
| 2     |        |     |
| **3** | **3**  | x   |
| --     | --    |     |
|       | 5      |     |

For variable expressions the approach is similar.  You would look for the GCF for the coefficient followed by the variable.


| $`12x`$ | $`20x^2`$ | GCF |
|---------|-----------|-----|
| 1       | 1         |     |
| 2       | 2         |     |
| 3       |           |     |
| 4x      | 4x        | x   |


Factoring and finding the GCF can be helpful in manipulating expressions and equations. For example, the equation $`9x + 12y`$ has 3 has its GCF. We can use the distributive property and rewrite it as $`3(3x + 4y)`$.

### Factoring Squares
Factoring can be used to simplify expressions with squared values. By using the difference of squares technique, you can rewrite equations and remove exponents. Perfect squares are numbers multiplied by themselves, like 4 times 4 equals 16. The formula a plus b-squared equals a-squared plus b-squared plus 2ab is helpful for solving quadratic equations. By plugging in values for a and b, you can see that the formula holds true. In the end, both sides of the equation will be equal when using known values for a and b.

$`(a + b)^2 = a^2 + b^2 + 2ab`$<br/>
$`a=2, b=3`$<br/>
$`(2 + 3)^2 = 2^2 + 3^2 + (2\cdot{2}\cdot{3})`$<br/>
$`5^2 = 4 + 9 + 12`$<br/>
$`25 = 25`$<br/>

## Quadratic Equations and Functions

### Intro to Quadratic Equations
Quadratic equations have squared terms and form parabolas when graphed. The highest order term determines if the parabola opens up or down. The vertex is where the parabola reaches its maximum or minimum y value, located on the line of symmetry. A parabola can have two x-intercepts where it crosses the x-axis, or none at all. Each y value corresponds to two x values equidistant from the line of symmetry.

The standard form of a quadratic equation is written as $`y = ax^2 + bx +c`$.

#### Positive exponent &rarr; Parabola open at the top
![image](https://github.com/millsks/edx-oc-math-ml-python/assets/35641675/2270d072-dd95-4bbf-9c28-fa933a98dac7)

#### Negative exponent &rarr; Parabola open at the bottom
![image](https://github.com/millsks/edx-oc-math-ml-python/assets/35641675/feac1c79-ea09-4e72-b8f1-91b4daf88b50)

## Functions
Functions are like machines that take an input and give one output. For example, a function called f adds 2 to the input x. Another function called g divides 10 by x, but it's undefined when x is 0. The set of numbers where a function is defined is called its domain. Function h squares the input x, always giving a non-negative result. The possible outputs for h are all real numbers greater than or equal to 0.

### Example 1
**Informal**<br/>
![image](https://github.com/millsks/edx-oc-math-ml-python/assets/35641675/1f02641a-75de-4264-acd3-0192bd0e5ae6)

**Formal**<br/>
![image](https://github.com/millsks/edx-oc-math-ml-python/assets/35641675/458fafd7-d966-41fc-9da0-f28a57b1e5ce)

**Graph Representation**<br/>
![image](https://github.com/millsks/edx-oc-math-ml-python/assets/35641675/d5d32393-155e-4a31-a953-2e61831fa5e8)

### Example 2
**Informal**<br/>
![image](https://github.com/millsks/edx-oc-math-ml-python/assets/35641675/3391e78b-6cb4-4e50-b862-d2ab5c1955aa)

**Formal**<br/>
![image](https://github.com/millsks/edx-oc-math-ml-python/assets/35641675/f3c0cc38-5864-4e44-98b9-63bcd81d8c1f)

**Graph Representation**<br/>
![image](https://github.com/millsks/edx-oc-math-ml-python/assets/35641675/1d56ae0a-f867-4d3a-945b-5f84dcff7a1c)
