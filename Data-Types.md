1. **byte**: 8-bit, minimum value of -128 and a maximum value of 127 (inclusive). Useful for saving memory in large arrays, where the memory savings actually matters.
2. **short**: 16-bit, minimum value of -32,768 and a maximum value of 32,767 (inclusive). You can use a short to save memory in large arrays, in situations where the memory savings actually matters.
3. **int**: 32-bit, minimum value of -2^31 and a maximum value of 2^31-1.
4. **long**: 64-bit, minimum value of -2^63 and a maximum value of 2^63-1.
5. **float**: Single-precision 32-bit IEEE 754 floating point. Use a float (instead of double) if you need to save memory in large arrays of floating point numbers. This data type should never be used for precise values, such as currency. For that, you will need to use the java.math.BigDecimal class instead.
6. **double**: Double-precision 64-bit IEEE 754 floating point. For decimal values, this data type is generally the default choice. As mentioned above, this data type should never be used for precise values, such as currency.
7. **boolean**: Two possible values: true and false. Use this data type for simple flags that track true/false conditions. This data type represents one bit of information, but its "size" isn't something that's precisely defined.
8. **char**: Single 16-bit Unicode character, minimum value of '\u0000' (or 0) and a maximum value of '\uffff' (or 65,535 inclusive).

# Default values
1. byte	                   0
2. short                   0
3. int	                   0
4. long	                   0L
5. float                   0.0f
6. double                  0.0d
7. char	                   '\u0000'
8. boolean                 false
9. String (or any object)  null
