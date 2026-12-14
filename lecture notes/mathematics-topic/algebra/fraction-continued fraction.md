---
title: Phân số, hỗn số, liên phân số
---

## Bài học:

(? giới thiệu một chút về định nghĩa đối tượng mà ta quan tâm ở phần bài học đó là gì ? được biểu diễn như thê nào ? giới thiệu cách viết chúng trên giấy trắng trước, rồi từ đó áp dụng chúng vào việc viết liên phân số trên soạn thảo LaTeX để giúp người dùng dễ hình dung hơn)

. . . tham khảo thêm từ bài tạp chí Epsilon: https://epsilonvn.github.io/archives/epsilon_vol01_2015February.pdf 

---

### Phân số 

Phân số (fraction) . . . 

Để viết phân số, ta sử dụng trực tiếp lệnh 

```tex
\frac{a}{b}
```

vào trong lệnh, môi trường viết toán học, mà không cần phải khai báo package gì thêm. 

#### inline math

Ví dụ phân số ở **inline math** 

```latex
\(\frac{1}{2}\)
```

$\frac{a}{b}$

#### display math

Ví dụ phân số ở **display math** 

```latex
\[\frac{1}{2}\]
```

$$
\frac{1}{2}
$$

Ví dụ tiếp theo là về việc ta viết phân số vào trong phân số ở chế độ toán học **display math** với ví dụ . . .

Nếu ta viết thông thường như sau: 

```tex
\[
r 
= \frac
    {
        \frac{c^2}{GM}
    }
    {
        1 + \frac{d}{GM} \cos\theta
    } 
= 
\frac{p}{1 + e \cos\theta}
\]
```

$$
    r = \frac{
            \frac{c^2}{GM}
        }
        {
            1+\frac{d}{GM} \cos\theta
        } 
        = 
        \frac{p}{1+e \cos\theta}
$$

Ta thấy phân số ở tử số và mẫu số của biểu thức thứ hai , đang có kích thước rất nhỏ so với  . Kích cỡ của chúng hiện tại là bằng với kích cỡ phân số khi viết chúng vào trong chế độ toán học **inline math** trên. 

Ta sẽ vận dụng một lệnh mới là

```tex
\dfrac{}{}
``` 

để căn chỉnh phương trình sao cho kích cỡ của chúng được đưa về chung với kích cỡ phân số khi viết ở chế độ toán học **display math**. 

Chữ **d** phía trước từ **frac** là viết tắt cho **displaystyle** mà bạn có thể tham khảo ở bảng sau đây: 

| Lệnh                 | Ví dụ                     | Kết quả từ ví dụ          | Ghi chú                                |
| :------------------- | ------------------------- | ------------------------- | -------------------------------------- |
| `\displaystyle`      | `\displaystyle(123)`      | $\displaystyle (123)$     |                                        |
| `\textstyle`         | `\textstyle(123)`         | $\textstyle (123)$        | Đây chính là kích cỡ mặc định của lệnh |
| `\scriptstyle`       | `\scriptstyle(123)`       | $\scriptstyle (123)$      |                                        |
| `\scriptscriptstyle` | `\scriptscriptstyle(123)` | $\scriptscriptstyle(123)$ |                                        |

Dựa vào bảng . . . (đánh số bảng) trên, ta có thể xác định được kích cỡ mặc định khi viết phân số ở chế độ **inline math** là `textstyle`. Còn ở **display math** là `\displaystyle`

Chúng sẽ còn bắt gặp lại từ **textstyle** , **displaystyle** này rất nhiều ở bên bài học với chủ đề toán học là [giải tích].  

So với lệnh `\frac` trên, lệnh `\dfrac` mới này không được hệ thống cài đặt sẵn. Khi sử dụng, người dùng nhớ cần phải khai báo thêm package `amsmath`. 

Chỉnh sửa lại đoạn mã . . . (đánh số) trên     

```tex
\documentclass{article}

\usepackage{amsmath}

\begin{document}

\[
r 
= \frac
    {
        \dfrac{c^2}{GM}
    }
    {
        1 + \dfrac{d}{GM} \cos\theta
    } 
= 
\frac{p}{1 + e \cos\theta}
\]

\end{document}
```

Kết quả hiển thị lúc này cho ra được sẽ là: 

$$
 r = \frac
        {
            \dfrac{c^2}{GM}
        }
        {
            1+\dfrac{d}{GM} \cos\theta
        } 
        = 
        \frac{p}{1+e \cos\theta}
$$

---

#### Ý thứ . . . : Viết lệnh `\dfrac{}` vào trong inline math

Vậy ta có thể vận dụng lệnh `\dfrac` trên để viết phân số ở chế độ toán học **inline math** được không ?

Tất nhiên là hoàn toàn có thể. Hãy cùng xem qua ví dụ sau: 

. . . (ví dụ) 

Ta thấy lúc này đây, phân số được viết ở chế độ **inline math** với kích cỡ `textstyle` sẽ được nâng lên thành kích cỡ `displaystyle`. 

Tuy vậy, khi viết chúng vào cùng đoạn văn bản thông thường như sau: 

. . . (ví dụ)

thì lúc này đây, người dùng có thể thấy rằng, phân số với kích cỡ `displaystyle` sẽ làm cho các dòng trong cùng một đoạn văn sẽ bị giãn cách không đồng đều, làm mất đi tính thẩm mĩ của tài liệu.  (câu hỏi tiếp vậy nếu không quan tâm đến thẩm mĩ thì sao)

Vậy nên, ta nên viết phân số ở chế độ **inline math** bằng lệnh `\frac` thông thường. Và chỉ nên vận dụng cách viết `\dfrac` trong các trường hợp đặc biệt qua ví dụ ở việc viết phân số trong chế độ toán học **display math** trên. 

Các câu hỏi, vấn đề cơ bản trên, cũng sẽ được áp dụng ở bên bài học [giải tích]() . 

--- 

#### Ý thứ . . . : Viết gọn phân số (1)

Đôi khi chúng ta cũng có thể viết gọn lại phân số lại như sau. 

Ví dụ thay vì viết $\dfrac{1}{2}$, ta có thể viết gọn lại thành $1/2$. 

Để làm được điều này trong soạn thảo LaTeX, ta chỉ cần nhập trực tiếp kí hiệu `/` trên bàn phím là xong. 

Chúng ta viết dạng ngắn gọn này thay cho  

Ví dụ về cách viết gọn lại phân số $\dfrac{\pi^2}{6}$ trong chế độ toán học **inline math**: 

```tex
\(\pi^2 / 6\)
```

Kết quả hiển thị cho ra được sẽ là: 

$$
\pi^2 / 6
$$

---

#### Ý thứ . . . : Viết gọn phân số (2)

Một cách khác nữa để viết phân số mà người dùng thường hay thấy ở các công thức nấu ăn (? đại loại những vấn đề như thế)

```latex
\(^1/_2\)
```

$^1/_2$ 

Người dùng có thể khai báo package 

```latex
\usepackage{xfrac}
```

rồi sau đó sử dụng lệnh 

```latex
\sfrac{}{}
```

để viết lại $^1/_2$. 

```latex
\documentclass{article}
\usepackage{xfrac} 
\begin{document}
 $\sfrac{1}{2}$ 
\end{document}
```

---

#### Ý  thứ . . . : Các ví dụ về viết phân số trong latex

Phép biến đổi Lorentz trong vật lý. 
$$
\gamma = \frac{1}{\sqrt{1 - \frac{v^2}{c^2}}}
$$

$$
\gamma = \frac{1}{\sqrt{1 - \dfrac{v^2}{c^2}}}
$$

$$
\gamma = \frac{1}{\sqrt{1 - v^2/c^2}}
$$

---

### Hỗn số: 

Hỗn số (mixed fraction) . . .

Để viết được hỗn số ta chỉ cần viết số nguyên đó đứng trước lệnh viết phân số: 

```latex
\[5 \frac{1}{2} = \frac{11}{2}\]
```

$$
5 \frac{1}{2} = \frac{11}{2}
$$

---

### Liên phân số (? ktr lại bản dịch)

Liên phân số (continued fraction) . . .

Để viết được liên phân số, trước tiên người dùng hãy cùng nhau quan sát lại cách ghi chúng vào giấy nháp thông thường. 

Vì sao ta đây là bước đầu tiên để biết cách viết liên phân số trong soạn thảo latex ? 

(. . . chúng sẽ giúp mọi người có một sự trực quan rất tốt, để từ đó áp dụng vào việc chuyển hóa vào các dòng mã lệnh. Vì các phân số khi viết được chuyển hóa sang latex, chúng lồng vào nhau có thể gây nên sự khó khăn ban đầu cho người học mới lần đầu viết chúng. Cụ thể)


. . . . hãy nhớ phải khai báo package `amsmath`. 

. . . (? viết nối tiếp phần trên)

Liên phân số cơ bản: 

```latex
\documentclass{article}

\usepackage[utf8]{vietnam}

\usepackage{amsmath}

\begin{document}

\[
  x = a_0 + \cfrac{1}{a_1 
          + \cfrac{1}{a_2 
          + \cfrac{1}{a_3 + \cfrac{1}{a_4}}}}
\]

\end{document}
```

Kết quả: 

$$
  x = a_0 + \cfrac{1}{a_1 
          + \cfrac{1}{a_2 
          + \cfrac{1}{a_3 + \cfrac{1}{a_4} } } }
$$

Các lệnh này phải được đặt vào trong lệnh hoặc môi trường viết toán học ở chế độ **display math**. 

>[!NOTE]
>Không nên viết liên phân số ở chế độ **inline math** . . . (? nguyên nhân, vì sao )

Ví dụ toán học về liên phân số Rogers – Ramanujan . . . (? thuộc lĩnh vực gì của toán học, nó đang nói về điều gì)[^1]

```latex
\documentclass{article}

\usepackage[utf8]{vietnam}

\usepackage{amsmath}

\begin{document}

\begin{equation}
       S(q) =  -R(-q) = \cfrac{q^{1/5}}{1 + 
           \cfrac{q}{1 + 
           \cfrac{q^2}{1 + 
           \cfrac{q^3}{1+ \cdots}}}}, \quad |q| < 1 
\end{equation}

hoặc cũng có thể viết lại thành: 

\begin{equation}
        R(q) = \cfrac{q^{1/5}}{1 + 
             \cfrac{q}{1 - 
             \cfrac{q^2}{1 - 
             \cfrac{q^3}{1 - \cdots}}}}, \quad |q| < 1 
\end{equation}

\end{document}
```

Kết quả: 

$$
       S(q) =  -R(-q) = \cfrac{q^{1/5}}{1 + 
           \cfrac{q}{1 + 
           \cfrac{q^2}{1 + 
           \cfrac{q^3}{1+ \cdots}}}}, \quad |q| < 1 
$$

hoặc

$$
\begin{equation}
        R(q) = \cfrac{q^{1/5}}{1 + 
           \cfrac{q}{1 - 
           \cfrac{q^2}{1 - 
           \cfrac{q^3}{1 - \cdots}}}}, \quad |q| < 1 
\end{equation}
$$

<div align="center">
<img src="LaTeX-Library-project-v1.0.0/Draft/draft img/Rogers–Ramanujan.jpg" alt="Rogers–Ramanujan">
</div>

<center>Nhà toán học người Anh   
Leonard James Rogers và nhà toán người Ấn Độ Srinivasa Ramanujan</center> 

--- 

## Foonote: 

[^1] Nguồn tham khảo liên phân số Roger-Ramanujan: https://arxiv.org/pdf/2512.19952 