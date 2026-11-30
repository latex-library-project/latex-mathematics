## Bổ sung bài học viết phương trình toán học

Người dùng có thể thay đổi số thứ tự nằm cạnh phương trình toán học, bằng cách sử dụng lệnh: 

```latex
\tag
```

được đặt bên trong môi trường `equation`. 

. . . .(? giới thiệu thêm về lệnh `\tag`)

Lệnh này được định nghĩa bên trong package `amsmath`, nên người dùng nhớ hãy kiểm tra xem mình đã khai báo package này hay chưa, nếu không hệ thống sẽ báo lỗi **Undefined control sequence**. 

Ví dụ: . . . (? tìm ví dụ và giải thích ví dụ lại sau)

```latex
\documentclass{article}

\usepackage{amsmath}

\begin{document}

\begin{equation} \tag{*}
    1 + 1 = 2
    \label{eq:*}
\end{equation}

\end{document}
```

--- 

## In đậm chữ cái Hy Lạp

Để in đậm chữ cái Hy Lạp, trước tiên người dùng cần phải khai báo gói `bm`

```latex
\usepackage{bm}
```

Sau đó, người dùng chỉ cần viết các chữ cái Hy Lạp vào trong dấu ngoặc nhọn của lệnh `\bm`. 

```latex
\bm
```

Lệnh này chỉ được sử dụng bên trong lệnh, môi trường viết toán học. 

Ví dụ: . . . 

```latex
\(\bm{\alpha}\)
```

Nếu như người dùng không thích khai báo package, mà muốn sử dụng một lệnh duy nhất để in đậm các chữ cái Hy Lạp, thì sử dụng qua lệnh: 

```latex
\boldsymbol{}
```

Ví dụ: . . . 

```latex
\(\boldsymbol{\alpha}\)
```

---

## Quy ước kiểu chữ cho toán học : 

https://www.shearsoneditorial.com/2012/07/typographical-conventions-for-mathematics/

---

## Một số phông chữ trong toán học 

Tham khảo từ: https://www.overleaf.com/learn/latex/Mathematical_fonts

Phông chữ toán học thông thường: 

```latex
\[ABC \ abc \ 123\]
```

$$ABC \ abc \ 123$$

Để các chữ cái toán học không bị in nghiêng như trên sử dụng lệnh `\mathrm`: 

```latex
\[\mathrm{ABC} \ \mathrm{abc} \ 123\]
```

$$\mathrm{ABC} \ \mathrm{abc} \ 123$$

Để các số được in nghiêng ta sử dụng lệnh `\mathit`: 

```latex
\[\mathit{ABC} \ \mathit{abc} \ \mathit{123}\]
```

$$\mathit{ABC} \ \mathit{abc} \ \mathit{123}$$

Để in đậm các cái toán học ta sử dụng lệnh `\mathbf`: 

```latex
\[\mathbf{ABC} \ \mathbf{abc} \ \mathbf{123}\]
```

$$\mathbf{ABC} \ \mathbf{abc} \ \mathbf{123}$$

Để . . . 

```latex
\[\mathsf{ABC} \ \mathsf{abc} \ \mathsf{123}\]
```

$$\mathsf{ABC} \ \mathsf{abc} \ \mathsf{123}$$

Để . . 

```latex
\[\mathtt{ABC} \ \mathtt{abc} \ \mathtt{123}\]
```

$$\mathtt{ABC} \ \mathtt{abc} \ \mathtt{123}$$

Để . . .

```latex
\[\mathcal{ABCDEF}\]
```

$$
\mathcal{ABCDEF}
$$

Để viết các tập số như tập tự nhiên $\mathbb{N}$, ..vv.. rước tiên ta cần phải khai báo package là `amssymb` hoặc `amsfonts`. Sau đó sử dụng lệnh `\mathbb`:  

```latex
\[\mathbb{NPZQRC}\]
```

$$
\mathbb{NPZQRC}
$$

Để viết các tập số như tập tự nhiên $\mathbb{N}$, ..vv.. rước tiên ta cần phải khai báo package là `amssymb` hoặc `amsfonts`. Sau đó sử dụng lệnh `\mathfrak`: 

```latex
\[\mathfrak{ABC} \ \mathfrak{abc} \ \mathfrak{123}\]
```

$$\mathfrak{ABC} \ \mathfrak{abc} \ \mathfrak{123}$$

Để . . ., trước tiên ta cần phải khai báo package là `mathrsfs`. Sau đó sử dụng lệnh `\mathscr`: 

```latex
\[\mathscr{ABCDEF}\] 
```

$$
\mathscr{ABCDEF} 
$$

--- 

## Viết phương trình theo mục lục (đặt tiêu đề lại)

Câu hỏi 1: Đối với chỉ riêng **section**. 

Trước tiên, người dùng cần phải khai báo package `amsmath`, sau đó chỉ cần chèn lệnh

```latex
\numberwithin{}{}
```

ở trước môi trường `equation`, . . . (? còn môi trường nào nữa ko)

```latex

```

Câu hỏi 2: Đối với việc có cả subsection bên trong cả section.  



--- 

## Chưa phân loại (tổng hợp đại trước)

Nơi đây chứa tạp nhám các loại toán học, sau đó mới phân loại sau. 

```tex
\documentclass{letter}
\usepackage[utf8]{vietnam}
\usepackage{mathtools}
\begin{document}

\(a', a'', a'''''''\)

\(\grave{a}\) 

\(\acute{a}\)

\(\check{a}\)

\(\breve{a}\) 

\(\tilde{a}\)

\(\not{a}\)

\(\dot{a}, \ddot{a}\)

\(\underline{a}\), \underline{a} 

\(\widetilde{AAA}\)

\(\stackrel\frown{AAA}\)

\(\overleftarrow{AB}\)

\_ Tích có hướng (?): 

\(\hat{x}\)

\_ Số phức liên hơp: 

+ \(\bar{z} = a - bi\)

+ \(\overline{z_1} = a_1 - b_1 i\) 

\_ Góc 

+ \(\widehat{O_1}\)

+ \(\widehat{\mathrm{ABC}}\)

\_ Vector

+ \(\vec{x}\) 

+ \(\vec{AB}\), \(\overrightarrow{AB}\)



\end{document}
```
