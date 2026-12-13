## Bài học:

Ta đã tìm hiểu cách để chèn toán học vào cùng với văn bản thông thường ở bài học [mở đầu](/Lecture%20notes/Mở%20đầu.md). Vậy nếu ngược lại, làm sao để ta có thể chèn văn bản thông thường vào lệnh hoặc môi trường toán học ?

Khi viết văn bản trong toán học, chẳng hạn . . . (nên viết lại thành một vấn đề ví dụ mới)

```latex
\documentclass{article}
\usepackage[utf8]{vietnam}
\begin{document}
\[
	Văn bản trong toán học
\]
\end{document}
```

Kết quả cho ra được là các từ sẽ được hệ thống sắp in nghiêng và bị dính vào nhau

$$
Văn bản trong toán học 
$$

Để viết được văn bản trong toán học, người dùng cần sử dụng lệnh 

```tex
\text{}
``` 

để ngăn cách phần toán học với phần văn bản.  

Lệnh này không được latex định nghĩa chính thức, mà phải khai báo thêm package `amsmath` ở phần [preamble]().  

Áp dụng điều này vào lại ở ví dụ trên ta có 

```latex
\documentclass{article}
\usepackage[utf8]{vietnam}
\usepackage{amsmath}
\begin{document}
\[
\text{Văn bản trong toán học}
\]
\end{document}
```

Kết quả lúc này sẽ khác hoàn toàn so với khi chưa thêm văn bản vào trong lệnh `\text`. 

$$
\text{Văn bản trong toán học}
$$

Một ví dụ toán học cụ thể trong việc viết văn bản thông thường vào lệnh hoặc môi trường viết toán học với hàm Mobius trong lý thuyết số.  Hàm Mobius được định nghĩa như sau: 

$$
\mu(d) = 
    \left\{
        \begin{aligned}
        1 & \text{ là tích của một số chẵn các số nguyên tố khác nhau}\\
        -1 & \text{ là tích của một số lẻ các số nguyên tố khác nhau}\\
        0 & \text{ có ước số là bình phương của một số nguyên tố}
        \end{aligned}
    \right.
$$

Viết lại trong latex ta được: 

```tex
\documentclass{article}
\usepackage[utf8]{vietnam}
\usepackage{amsmath}
\begin{document}

\[
\mu(d) = 
    \left\{
        \begin{aligned}
        1 & \text{ là tích của một số chẵn các số nguyên tố khác nhau}\\
        -1 & \text{ là tích của một số lẻ các số nguyên tố khác nhau}\\
        0 & \text{ có ước số là bình phương của một số nguyên tố}
        \end{aligned}
    \right.
\]

\end{document}
```

<div align="center">
	<img src="#" alt="Mobius">
</div> 
<center>Nhà toán học và thiên văn người Đức August Ferdinand Möbius</center>

---

## Tài liệu tham khảo: 

\[1]: https://en.wikipedia.org/wiki/Divergence_of_the_sum_of_the_reciprocals_of_the_primes#Partial_sums (viết văn bản thông thường vào toán học).

\[2]: Ví dụ về ghi văn bản thông thường vào văn bản toán học với ví dụ về định nghĩa hàm Mobius: https://epsilonvn.github.io/archives/epsilon_vol02_2015April.pdf trang 42.

