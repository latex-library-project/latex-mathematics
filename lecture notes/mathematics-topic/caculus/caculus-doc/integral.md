## Bài học: 

### Ý thứ nhất: Inline math

Kí hiệu tích phân: 

```latex
\int
```

$\int$

Cách trình bày tương tự như bài học viết kí hiệu tổng. 

**inline math** (sau thay bằng bài học mẹo tính tích phân của nhà vật lý học Richard Feynman)

```latex
\(\int_a^b f(x) \mathrm{d}x = F(b) - F(a)\)
```

$\int_a^b f(x) \mathrm{d}x = F(b) - F(a)$

### Ý thứ hai: display math

**display math** 

$$
\int_a^b f(x) \mathrm{d}x = F(b) - F(a)
$$


### Ý thứ . . . : Một cách khác để trình bày kí hiệu tích phân. 

Trước tiên cần khai báo package `amsmath` và để thêm tùy chọn (options) là `intlimits`:

```tex
\usepackage[intlimits]{amsmath}
```

**inline math** 

```latex
\(\int\limits_a^b f(x) \mathrm{d}x = F(b) - F(a)\)
```

$\int\limits_a^b f(x) \mathrm{d}x = F(b) - F(a)$  

hoặc

```latex
\(\displaystyle\int\limits_a^b f(x) \mathrm{d}x = F(b) - F(a)\)
```

$\displaystyle\int\limits_a^bb f(x) \mathrm{d}x = F(b) - F(a)$

**display math** 

```latex
\[\int\limits_a^b f(x) \mathrm{d}x = F(b) - F(a)\]
```

$$
\int\limits_a^b f(x) \mathrm{d}x = F(b) - F(a)
$$


### Ý thứ . . .: Khai triển tích phân của một hàm số: 

. . . 

```latex
\[\int\limits_a^b f(x) \mathrm{d}x = f(x)|^a_b = F(b) - F(a)\]
```

$$
\int\limits_a^b f(x) \mathrm{d}x = f(x)|^a_b = F(b) - F(a)
$$

. . .

```tex
\[\int\limits_2^3 x^2 \mathrm{d}x = \left.\frac{x^3}{3}\right|^3_2 = \frac{3^3}{3} - \frac{2^3}{3} = \frac{19}{3}\]
```

$$
\int\limits_2^3 x^2 \mathrm{d}x = \left.\frac{x^3}{3}\right|^3_2 = \frac{3^3}{3} - \frac{2^3}{3} = \frac{19}{3}
$$
