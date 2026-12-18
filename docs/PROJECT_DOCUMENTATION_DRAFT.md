# MATRIXMATE
## Interactive Matrix Calculator with an AI-Powered Math Companion

**Course:** MATH 018 — Long Examination 2: Linear Algebra Programming Project  
**Program and Section:** ____________________  
**Group Members:** ____________________  
**Instructor:** ____________________  
**Date of Submission:** ____________________

---

## 1. INTRODUCTION

MatrixMate is a web-based educational calculator designed to help students perform and understand common matrix operations in Linear Algebra. It allows users to create matrices, enter numerical values, validate mathematical conditions, and calculate results through an interactive interface.

The application supports six fundamental matrix operations: addition, subtraction, multiplication, transpose, determinant, and inverse. It also provides mathematical formulas, calculation history, customizable themes, sound preferences, and an AI-powered Math Companion called Mati, which assists users in understanding mathematical concepts and procedures.

The matrix calculator serves as the application's primary feature. Its computational functions operate independently in the browser, allowing users to perform matrix calculations without requiring an internet connection. The AI Math Companion, on the other hand, requires an active internet connection to communicate with the configured AI service.

## 2. OBJECTIVES

1. Develop a functional web-based matrix calculator supporting addition, subtraction, multiplication, transpose, determinant, and inverse.
2. Implement accurate mathematical algorithms and appropriate validation for matrices with dimensions ranging from 1 × 1 to 5 × 5.
3. Present mathematical inputs, formulas, procedures, and results through an organized and user-friendly interface.
4. Provide a formula reference and calculation history to support students in reviewing mathematical concepts and previous computations.
5. Integrate an AI-powered Math Companion that provides educational explanations and answers questions related to Linear Algebra.
6. Implement customizable interface features, including light mode, dark mode, and optional sound effects.
7. Maintain secure communication between the frontend and AI service through a backend API without exposing sensitive credentials.

## 3. MATHEMATICAL CONCEPTS

### 3.1 Matrix Addition

Matrix addition is performed by adding corresponding elements of two matrices. The matrices must have the same dimensions for the operation to be defined.

Formula:

cᵢⱼ = aᵢⱼ + bᵢⱼ

### 3.2 Matrix Subtraction

Matrix subtraction involves subtracting corresponding elements of one matrix from another. Both matrices must have identical dimensions.

Formula:

cᵢⱼ = aᵢⱼ − bᵢⱼ

### 3.3 Matrix Multiplication

Matrix multiplication is possible when the number of columns in the first matrix is equal to the number of rows in the second matrix.

If matrix A has dimensions m × n and matrix B has dimensions n × p, their product AB will have dimensions m × p.

Formula:

cᵢⱼ = Σₖ aᵢₖbₖⱼ

Each element of the resulting matrix is obtained by multiplying the corresponding elements of a row from the first matrix and a column from the second matrix, then adding their products.

### 3.4 Matrix Transpose

The transpose of a matrix is obtained by interchanging its rows and columns. If matrix A has dimensions m × n, its transpose Aᵀ will have dimensions n × m.

### 3.5 Determinant

The determinant is a scalar value associated with a square matrix. It is commonly used to determine whether a matrix is invertible.

For a 2 × 2 matrix:

A = [[a, b], [c, d]]

Formula:

det(A) = ad − bc

For larger square matrices, MatrixMate uses Gaussian elimination with partial pivoting to calculate the determinant. Row exchanges are accounted for when determining the sign of the resulting determinant.

### 3.6 Matrix Inverse

The inverse of a square matrix A is another matrix, denoted by A⁻¹, that satisfies the following relationship:

AA⁻¹ = A⁻¹A = I

where I represents the identity matrix.

A matrix has an inverse only when its determinant is nonzero. MatrixMate uses the Gauss–Jordan elimination method by transforming the augmented matrix [A | I]. If the left portion is successfully reduced to the identity matrix, the right portion becomes the inverse of the original matrix.

If the matrix is singular, the application displays an appropriate message indicating that its inverse does not exist.

## 4. METHODOLOGY

MatrixMate follows a structured computational process to ensure that matrix operations are performed accurately.

1. **Operation Selection:** The user selects the desired matrix operation.
2. **Dimension Configuration:** The user specifies the number of rows and columns for the required matrices.
3. **Matrix Input:** The application dynamically generates input fields where users can enter positive numbers, negative numbers, decimals, and zero.
4. **Input Validation:** The application checks whether all entries contain valid numerical values.
5. **Dimension Validation:** The application verifies whether the selected operation satisfies the mathematical requirements of the matrices.
6. **Matrix Computation:** JavaScript algorithms perform the selected mathematical operation.
7. **Result Presentation:** The application displays the original matrices, selected operation, relevant formula, and computed result.
8. **Calculation History:** Completed calculations are stored in the browser's local storage, allowing users to review previous operations.
9. **AI Assistance:** When users submit questions to Mati, the frontend sends the conversation data to the backend endpoint. The backend securely communicates with the configured AI provider and returns the generated explanation to the application.

The calculator's mathematical functions remain independent of the AI service, ensuring that users can continue performing matrix operations even when the AI service or internet connection is unavailable.

## 5. PROGRAM DEMONSTRATION

The following screenshots document the actual implementation and functionality of MatrixMate.

**Figure 1.** Main MatrixMate interface and calculator workspace.

**Figure 2.** Matrix input panels and dimension selectors.

**Figure 3.** Sample matrix operation showing the input matrices, formula, and computed result.

**Figure 4.** Formula reference and calculation history sections.

**Figure 5.** Mati AI Math Companion showing an actual response from the configured AI service.

**Figure 6.** Light mode and dark mode interface.

**Figure 7.** Responsive application interface on a mobile device.

*Note: Insert actual screenshots captured from the tested application. Only include features that have been successfully implemented and verified.*

## 6. SAMPLE COMPUTATIONS

### Sample 1: Matrix Addition

Given:

A = [[1, 2], [3, 4]]

B = [[5, 6], [7, 8]]

Add the corresponding elements:

A + B = [[1+5, 2+6], [3+7, 4+8]]

Therefore:

A + B = [[6, 8], [10, 12]]

### Sample 2: Determinant and Matrix Inverse

Given:

A = [[1, 2], [3, 4]]

First, calculate the determinant:

det(A) = (1)(4) − (2)(3)

det(A) = 4 − 6

det(A) = −2

Since the determinant is nonzero, the matrix has an inverse.

For a 2 × 2 matrix, the inverse is calculated using:

A⁻¹ = 1/(ad − bc) [[d, −b], [−c, a]]

Substituting the values:

A⁻¹ = 1/(−2) [[4, −2], [−3, 1]]

Therefore:

A⁻¹ = [[−2, 1], [1.5, −0.5]]

## 7. CONCLUSION

MatrixMate demonstrates the practical application of Linear Algebra through an interactive web-based calculator. By incorporating six fundamental matrix operations, the application allows students to perform computations while understanding the mathematical principles behind each process.

The integration of formula references, calculation history, customizable interface settings, and an AI-powered Math Companion further supports the application's educational purpose. Through the use of JavaScript for mathematical computations and a secure backend for AI communication, MatrixMate combines fundamental mathematical concepts with modern web development technologies.

Ultimately, the project aims to make learning and performing matrix operations more accessible, interactive, and understandable for students.

## 8. REFERENCES

GitHub. (n.d.). *GitHub documentation*. https://docs.github.com/en

Khan Academy. (n.d.). *Linear algebra*. https://www.khanacademy.org/math/linear-algebra

Massachusetts Institute of Technology. (2010). *Linear algebra (18.06), Spring 2010*. MIT OpenCourseWare. https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/

MDN Web Docs. (n.d.). *JavaScript guide*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide

MDN Web Docs. (n.d.). *Web Storage API*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API

OpenAI. (n.d.). *API reference*. https://developers.openai.com/api/reference/overview/

OpenAI. (n.d.). *Developer quickstart*. https://developers.openai.com/api/docs/quickstart

Vercel. (n.d.). *Environment variables*. https://vercel.com/docs/environment-variables

Vercel. (n.d.). *Functions*. https://vercel.com/docs/functions

**Course Material**

MATH 018. (n.d.). *Long Examination 2: Linear Algebra Programming Project* [Course project instructions].
