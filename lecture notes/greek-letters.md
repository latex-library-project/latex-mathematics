---
title: Chữ cái Hy Lạp
---

## Bài học:

### Cách viết:

Để viết kí hiệu, chữ cái toán học trong chế độ toán học là `inline math`, cũng như là `display math`, người dùng chỉ cần viết chúng ở bên trong các các cặp kí hiệu, môi trường mà người viết đã trình bày ở [`inline math`, `display math`](). 

Ví dụ về . . . 

```tex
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

Tuy vậy, người dùng cần quan tâm đến một số quy ước về cách viết chữ cái Hy Lạp sau . . .: 



#### In đậm chữ cái Hy Lạp:

Có hai cách phổ biến để in đậm chữ cái Hy Lạp, 1 cách bạn chỉ cần sử dụng lệnh trực tiếp đã được hệ thống khai báo sẵn, còn cách còn lại phải thêm package bên ngoài. 

Để in đậm chữ cái Hy Lạp, trước tiên người dùng cần phải khai báo gói `bm`

```tex
\usepackage{bm}
```

Sau đó, người dùng chỉ cần viết các chữ cái Hy Lạp vào trong dấu ngoặc nhọn của lệnh `\bm`. 

```tex
\bm
```

Lệnh này chỉ được sử dụng bên trong lệnh, môi trường viết toán học. 

Ví dụ: . . . 

```tex
\(\bm{\alpha}\)
```

Nếu như người dùng không thích khai báo package, mà muốn sử dụng một lệnh duy nhất để in đậm các chữ cái Hy Lạp, thì sử dụng qua lệnh: 

```tex
\boldsymbol{}
```

Ví dụ: . . . 

```tex
\(\boldsymbol{\alpha}\)
```