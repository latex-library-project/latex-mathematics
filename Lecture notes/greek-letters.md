---
title: Chữ cái Hy Lạp
---

## Bài học:

### Cách viết:

Để viết kí hiệu, chữ cái toán học ở chế độ là `inline math`, cũng như là `display math`, người dùng chỉ cần viết chúng ở bên trong các các cặp kí hiệu, môi trường mà người viết đã trình bày ở [`inline math`, `display math`](). 

Ví dụ về . . . 

```latex
\documentclass{article}
\begin{document}
\[
	(i \gamma^\mu \partial_\mu - m) \psi = 0
\]
\end{document}
```

Người dùng có thể thấy, trong phương trình tính . . . của nhà vật lý Paul Dirac, có các chữ cái Hy Lạp lần lượt là $\gamma$ (đọc là gamma) và $\mu$ (đọc là mu) được dùng để . . . (? để làm gì trong phương trình đó)

$$
	(i \gamma^\mu \partial_\mu - m) \psi = 0
$$

<div align="center">
	<img src="LaTeX-Library-project-v1.0.0/images/Paul Dirac.jpg" alt="Paul Dirac">
</div>
<center>Nhà vật lý lý thuyết người Anh Paul DIrac</center>

Người dùng có thể tham khảo đầy đủ ở [danh sách các kí hiệu, chữ cái trong toán học](), nếu như người dùng chưa biết cách ghi hoặc là nếu quên cách ghi các chữ cái toán học đó trong lúc soạn thảo LaTeX.   

### In đậm chữ cái Hy Lạp:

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