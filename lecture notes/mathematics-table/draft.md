---
title: Toán học và bảng
description: Sử dụng bảng vào trong toán học
---
## Bài học: 

Các ví dụ: 

+ Tạo bảng Cayley trong môn cấu trúc đại số. 
+ Tạo bảng của phép tính Ruffini - Horner cho phép chia hai đa thức. 
+ Tạo bảng dãy Farey 

--- 

### Ý thứ . . . : Tạo bảng Cayley

Mình thử nghiệm bằng môi trường `array`: 

```tex
% This document is compiled using pdfLaTeX
% You can switch XeLaTeX/pdfLaTeX/LaTeX/LuaLaTeX in Settings

\documentclass{article}

\usepackage[utf8]{vietnam}

\begin{document}

Sử dụng môi trường \verb|array|: 

\[
    \begin{array}{r|rrrr}
        * & e & a & b & c \\
        \hline 
        e & e & a & b & c \\
        a & a & e & c & b \\
        b & b & c & e & a \\
        c & c & b & a & e
    \end{array} 
\]

\end{document}
```

Tham khảo từ https://people.tamu.edu/~yvorobets//MATH433-2019A/Lect2-08web.pdf slide số 6. 

$$
    \begin{array}{r|rrrr}
        * & e & a & b & c \\
        \hline 
        e & e & a & b & c \\
        a & a & e & c & b \\
        b & b & c & e & a \\
        c & c & b & a & e
    \end{array} 
$$

---

### Ý thứ . . . :  Lược đồ Ruffini - Horner

Tạo bảng của phép tính Ruffini - Horner cho phép chia hai đa thức.  

Sử dụng thủ công môi trường `array` tiếp: 

Tham khảo lại từ cuốn lý thuyết số sơ cấp của thầy Châu và thầy Cường sau. 

Ở đây , sử dụng sơ khai là môi trường `tabular`. 

Giả sử cho đa thức tổng quát : 

$$
    f(x) = a_{0}x^n + a_{1}x^{n-1} + a_{2}x^{n-2} + \dots + a_{n-1}x^{1} + a_{n}     
$$

Khi đó đa thức thương $(g(x) = b_{0}x^{n-1} + b_{1}x^{n-2} + \dots + b_{n-1}$ và đa thức dư được xác định theo lược đồ Ruffini-Horner: 

$$
    \begin{array}{|c|c|c|c|c|c|}
        \hline
        x & a_{0}         & a_{1}                 & \dots & a_{n-1}                       & a_{n}\\
        \hline
        a & b_{0} = a_{0} & b_1 = b_{0} a + a_{1} & \dots & b_{n-1} = b_{n-2} a + a_{n-1} & r = b_{n-1} a + a_{n} \\
        \hline
    \end{array}
$$

```tex
\documentclass{article}

\begin{document}

\[
    \begin{array}{|c|c|c|c|c|c|}
        \hline
        x & a_{0}         & a_{1}                 & \dots & a_{n-1}                       & a_{n}\\
        \hline
        a & b_{0} = a_{0} & b_1 = b_{0} a + a_{1} & \dots & b_{n-1} = b_{n-2} a + a_{n-1} & r = b_{n-1} a + a_{n} \\
        \hline
    \end{array}
\]

\end{document}
```


----

### Ý thứ . . . : Dãy số Farey  

Vẫn sử dụng cơ bản môi trường `array`: 

```tex
\documentclass{article}

\usepackage[utf8]{vietnam}

\usepackage{amsmath}

\begin{document}

\[
    \begin{array}{cccccccccc}
       \text{Bậc}        &              &              &              &              &              &              &              & \\[1em]
        1 & \dfrac{0}{1} &              & \dfrac{1}{2} &              & \dfrac{1}{1} &              & \dfrac{2}{1} &              & \dfrac{1}{0} \\[1em]
        2 & \dfrac{0}{1} &              &              &              & \dfrac{1}{1} &              &              &              & \dfrac{1}{0} \\[1em]        
        3 & \dfrac{0}{1} & \dfrac{1}{3} & \dfrac{1}{2} & \dfrac{2}{3} & \dfrac{1}{1} & \dfrac{3}{2} & \dfrac{2}{1} & \dfrac{3}{1} & \dfrac{1}{0}
    \end{array}
\]

\end{document}
```

$$
    \begin{array}{cccccccccc}
       \text{Bậc}        &              &              &              &              &              &              &              & \\[1em]
        1 & \dfrac{0}{1} &              & \dfrac{1}{2} &              & \dfrac{1}{1} &              & \dfrac{2}{1} &              & \dfrac{1}{0} \\[1em]
        2 & \dfrac{0}{1} &              &              &              & \dfrac{1}{1} &              &              &              & \dfrac{1}{0} \\[1em]        
        3 & \dfrac{0}{1} & \dfrac{1}{3} & \dfrac{1}{2} & \dfrac{2}{3} & \dfrac{1}{1} & \dfrac{3}{2} & \dfrac{2}{1} & \dfrac{3}{1} & \dfrac{1}{0}
    \end{array}
$$
