---
title: Danh sách các kí hiệu, chữ cái toán học
description: Nơi đây tôi sẽ sưu tập một số kí hiệu toán học quan trọng, và cách sử dụng chúng. 
---

## Bài học:

Tham khảo trang 70 tài liệu đây: **Một tài liệu ngắn gọn giới thiệu về LATEX 2ε - hay LATEX 2ε trong 155 phút**,  https://www.cmor-faculty.rice.edu/~heinken/latex/symbols.pdf, https://www.cmor-faculty.rice.edu/~heinken/latex/symbols.pdf, cũng như là **LaTeX Formal Methods Reference**  https://www.cs.put.poznan.pl/ksiek/latexmath.html#id2  

---

### Các dấu trọng âm trong chế độ soạn thảo toán học: 

| Lệnh        | Kí hiệu     | Lệnh        | Kí hiệu     | Lệnh          | Kí hiệu       | Lệnh            | Kí hiệu         |
| :---------- | ----------- | ----------- | ----------- | ------------- | ------------- | --------------- | --------------- |
| `\hat{a}`   | $\hat{a}$   | `\check{a}` | $\check{a}$ | `\tilde{a}`   | $\tilde{a}$   | `\acute{a}`     | $\acute{a}$     |
| `\grave{a}` | $\grave{a}$ | `\dot{a}`   | $\dot{a}$   | `\ddot{a}`    | $\ddot{a}$    | `\breve{a}`     | $\breve{a}$     |
| `\bar{a}`   | $\bar{a}$   | `\vec{a}`   | $\vec{a}$   | `\widehat{A}` | $\widehat{A}$ | `\widetilde{A}` | $\widetilde{A}$ |

---

### Các chữ cái Hy Lạp viết thường:

![](LaTeX-Library-project-v1.0.0/images/img6.1.jpg)

(trang chú trang 57 từ tài liệu **Một tài liệu ngắn gọn giới thiệu về LATEX 2ε - hay LATEX 2ε trong 155 phút**)

| Lệnh     | Kí hiệu  | Lệnh        | Kí hiệu     | Lệnh     | Kí hiệu  | Lệnh       | Kí hiệu    |
| :------- | -------- | ----------- | ----------- | -------- | -------- | ---------- | ---------- |
| `\alpha` | $\alpha$ | `\theta`    | $\theta$    | `o`      | $o$      | `\upsilon` | $\upsilon$ |
| `\beta`  | $\beta$  | `\vartheta` | $\vartheta$ | `\pi`    | $\pi$    | `\phi`     | $\phi$     |
| `\gamma` | $\gamma$ | `\iota`     | $\iota$     | `\varpi` | $\varpi$ | `\varphi`  | $\varphi$  |
| `\delta` | $\delta$ | `\kappa`    | $\kappa$    | `\rho`   | $\rho$   | `\chi`     | $\chi$     |
|          |          |             |             |          |          |            |            |

--- 

### Hàm và toán tử trong toán học (?): 

$\mathrm{ord}_{n}(a)$

$\deg$

---

### . . . (? kí hiệu gì đây): 

Đơn vị Angstrom 

```latex
\(\mathring{A}\)
```

$\mathring{A}$ 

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

---

## Tài liệu tham khảo: 

\[1]: Tham khảo và chỉnh sửa từ: https://sg.mirrors.cicku.me/ctan/info/symbols/comprehensive/symbols-a4.pdf 
