---
title: Một số phông chữ trong toán học
---

## Bài học:

Phông chữ toán học thông thường: 

```tex
\[ABC \ abc \ 123\]
```

$$ABC \ abc \ 123$$

Để các chữ cái toán học không bị in nghiêng như trên sử dụng lệnh `\mathrm`: 

```tex
\[\mathrm{ABC} \ \mathrm{abc} \ 123\]
```

$$\mathrm{ABC} \ \mathrm{abc} \ 123$$

Để các số được in nghiêng ta sử dụng lệnh `\mathit`: 

```tex
\[\mathit{ABC} \ \mathit{abc} \ \mathit{123}\]
```

$$\mathit{ABC} \ \mathit{abc} \ \mathit{123}$$

Để in đậm các cái toán học ta sử dụng lệnh `\mathbf`: 

```tex
\[\mathbf{ABC} \ \mathbf{abc} \ \mathbf{123}\]
```

$$\mathbf{ABC} \ \mathbf{abc} \ \mathbf{123}$$

Để . . . 

```tex
\[\mathsf{ABC} \ \mathsf{abc} \ \mathsf{123}\]
```

$$\mathsf{ABC} \ \mathsf{abc} \ \mathsf{123}$$

Để . . 

```tex
\[\mathtt{ABC} \ \mathtt{abc} \ \mathtt{123}\]
```

$$\mathtt{ABC} \ \mathtt{abc} \ \mathtt{123}$$

Để . . .

```tex
\[\mathcal{ABCDEF}\]
```

$$
\mathcal{ABCDEF}
$$

Để viết các tập số như tập tự nhiên $\mathbb{N}$, ..vv.. trước tiên ta cần phải khai báo package là `amssymb` hoặc `amsfonts`. Sau đó sử dụng lệnh `\mathbb`:  

```tex
\[\mathbb{NPZQRC}\]
```

$$
\mathbb{NPZQRC}
$$

Ví dụ: 

$$
\mathbb{R}^n . . .
$$

Để . . . Sau đó sử dụng lệnh `\mathfrak`: 

```tex
\[\mathfrak{ABC} \ \mathfrak{abc} \ \mathfrak{123}\]
```

$$\mathfrak{ABC} \ \mathfrak{abc} \ \mathfrak{123}$$

Để . . ., trước tiên ta cần phải khai báo package là `mathrsfs`. Sau đó sử dụng lệnh `\mathscr`: 

```tex
\[\mathscr{ABCDEF}\] 
```

$$
\mathscr{ABCDEF} 
$$

---

## Tài liệu tham khảo:

\[1]: https://www.overleaf.com/learn/latex/Mathematical_fonts