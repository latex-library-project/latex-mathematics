 ## Bài học: 

(Sẽ thay bằng các ví dụ có liên kết với nhau cụ thể sau)

---

### Ý thứ . . . : Cách sử dụng cơ bản

Để viết được tiên đề, định nghĩa, định lý ..vv.. trong soạn thảo LaTeX, trước tiên người dùng sẽ cần phải khai báo chúng vào lệnh 

```tex
\newtheorem{name}{text}
```

trong đó: 

+ `name`: là . . . 
+ `text`: là . . .

(? lệnh này được đặt ở đâu trong cấu trúc soạn thảo latex, giới thiệu thêm đôi nét về lệnh mới này, cũng như lệnh này có vai trò, ý nghĩa gì trong xuyên suốt trong phần bài học latex này)  

Khi biên dịch sang trang tài liệu, nếu như các từ "tiên đề", "định nghĩa", "định lý", ..vv.. được viết bằng ngôn ngữ tiếng Anh, thì các từ đó cũng sẽ xuất hiện trong trang tài liệu cũng sẽ là tiếng Anh. 

Ví dụ về lệnh `newtheorem` nhằm tạo môi trường `theorem` với phát biểu bằng lời về định lý Alembert - Gauss trong bộ môn đại số. Trong đó, từ **định lý** được viết bằng [tiếng Anh](): 

```tex
\documentclass{article}

\newtheorem{theorem}{theorem}

\begin{document}

\begin{theorem}
	Every polynomial of positive degree over the field of complex numbers has at least one complex root. We say that the field of complex numbers is algebraically closed.
\end{theorem}

\end{document}
```

> [!NOTE]
> Điều này cũng được áp dụng tương tự với tất cả với [ngôn ngữ khác](). 

Chẳng hạn, để viết các từ "tiên đề", "định lý", "định nghĩa", ..vv.. đang là tiếng Anh sang tiếng Việt. Trước tiên, người dùng cần phải khai báo package [ngôn ngữ tiếng Việt ]() ở phần preamble của soạn thảo latex:

```tex
\usepackage{utf8}{vietnam}
```

Sau đó chỉ cần viết lại các từ đó ở phần `text` , chẳng hạn ở ví dụ . . . (? đánh số thứ tự) trên là từ "Theorem" trong tiếng Anh thành từ "Định lý" trong tiếng Việt là hoàn tất. Dù phần `name` vẫn để là từ tiếng Anh, nhưng đó chỉ đóng vai trò như là khai báo (? chưa chuẩn thuật ngữ lắm nhỉ) môi trường như bao môi trường khác mà ta đã học ở các bài học khác.

```tex
\documentclass{article}

\usepackage[utf8]{vietnam}

\newtheorem{theorem}{Định lý}

\begin{document}

\begin{theorem}
    Mỗi đa thức bậc dương trên trường các số phức, có ít nhất một nghiệm phức. Ta nói rằng, trường các số phức là một trường đóng đại số. 
\end{theorem}

\end{document}
```

>[!NOTE]
> Người dùng nên đồng bộ việc trình bày tài liệu bằng ngôn ngữ nào, thì nên khởi tạo phần `text` ở lệnh `\newtheorem` theo đúng ngôn ngữ trình bày đó. 

Khi viết "định lý" ở hai ví dụ trên, người viết đã đồng bộ theo đúng ngôn ngữ trình bày, giúp người học có thể hình dung được ghi chú ... (? đánh số thứ tự) ở trên.

---

### Ý thứ . . . : Viết tên trực tiếp tác giả định lý đó 

#### Ý thứ . . .  chấm một: Giới thiệu 

Bên cạnh việc ghi định nghĩa 1, định lý 2, bổ đề 3, ..vv.. Trong một số tài liệu (? thuộc về tài liệu dạng nào) giới thiệu về định lý nào đó quan trọng , chúng ta sẽ thấy các tác giả bài viết ghi tên trực tiếp tác giả của bổ đề , định lý đó ..vv.. 

(? . . . ảnh minh họa)

#### Ý thứ . . .  chấm hai: Cách giải quyết

Tương tự như việc khai báo định lý trên, ta cũng sẽ sử dụng lệnh `\newtheorem` để khai báo tên tác giả của định lý. 

Cụ thể, thay vì để bên trong `text` ở ví dụ . . . (? đánh số ví dụ) chỉ mỗi từ "Định lý"

```tex
\newtheorem{theorem}{Định lý}
```

Lúc này, ta sẽ thêm tác giả ngay sau từ "Định lý" đó. 

```tex
\newtheorem{theorem}{Định lý Alembert - Gauss}
```

được tìm ... đưa ra, . . . (? kèm theo một chút lịch sử của định lý đó) 

Viết lại đoạn mã trên ta được: 

```tex
\documentclass{article}

\usepackage[utf8]{vietnam}

\newtheorem{theorem}{Định lý Alembert--Gauss}

\begin{document}

\begin{theorem}
    Mỗi đa thức bậc dương trên trường các số phức, có ít nhất một nghiệm phức. Ta nói rằng, trường các số phức là một trường đóng đại số. 
\end{theorem}

\end{document}
```

Khi biên dịch tài liệu, người dùng có thể thấy rằng, bên cạnh từ "Định lý Alembert - Gauss" đó trên trang tài liệu, vẫn sẽ xuất hiện số thứ tự, trong trường hợp này là không cần thiết, được hệ thống latex mặc định thêm vào bên cạnh chúng. 

. . . (Để không muốn có số thứ tự bên cạnh. . . ), trước tiên người dùng cần phải khai báo package sau: 

```tex
\usepackage{amsthm} % for theorem environments
```

. . . (? giới thiệu và giải thích đôi chút gói amsthm này)  

Sau đó, người dùng chỉ cần sử dụng lệnh

```tex
\newtheorem*{name}{text}
```

Quay lại với ví dụ . . . , lúc này đoạn mã có được sẽ là: 

```tex
\documentclass{article}

\usepackage[utf8]{vietnam}

\usepackage{amsthm}

\newtheorem{theorem}{Định lý Alembert--Gauss}

\begin{document}

\begin{theorem}
    Mỗi đa thức bậc dương trên trường các số phức, có ít nhất một nghiệm phức. Ta nói rằng, trường các số phức là một trường đóng đại số. 
\end{theorem}

\end{document}
```

Người dùng có thể thấy rằng, bên cạnh "Định lý Alembert - Gauss" đó, không còn xuất hiện số thứ tự bên cạnh nữa. 

#### Ý thứ . . . chấm ba: Chú ý về dấu nối nhiều tên tác giả 

Khi viết tên gọi chính của định lý có nhiều hơn hoặc bằng 2 tác giả, ví dụ như định lý Gauss-Wantzel, ở kí tự - (? ko biết chuẩn này được phân nhóm là kí tự ko, cần ktr lại), thì ta nên viết kí tự đó trong latex là 

```tex
--
```

thay vì chỉ viết trực tiếp kí tự đó từ bàn phím duy nhất một lần. 

**Câu hỏi**: Vì sao ta phải làm điều này ? Có cần thiết quan trọng hay ko ? Nếu ko ghi cách viết hướng dẫn đó thì sao ?  

>[!NOTE]
> Khi viết nhiều tên tác giả của tiên đề, định nghĩa, định lý , ..vv.. đó, thay vì sử dụng một kí tự `-` (? đọc là sao), chúng ta sẽ gõ hai lần kí tự đó để tạo một kí tự gạch nối . . . (? vì sao thế nhỉ)

Cụ thể thay vì viết 

```tex
[Alembert-Gauss]
```

như trên. Ta sẽ sửa lại bằng hai lần kí tự đó `--`: 

```tex
[Alembert--Gauss]
```

Tổng hợp lại ta được: 

```tex
\documentclass{article}

\usepackage[utf8]{vietnam}

\usepackage{amsthm}

\newtheorem{theorem}{Định lý Alembert--Gauss}

\begin{document}

\begin{theorem}
    Mỗi đa thức bậc dương trên trường các số phức, có ít nhất một nghiệm phức. Ta nói rằng, trường các số phức là một trường đóng đại số. 
\end{theorem}

\end{document}
```

#### Ý thứ . . . chấm tư: Viết định lý mới

Khi người dùng muốn viết định lý mới, nếu như người dùng sử dụng lại môi trường **theorem** đã được định nghĩa ban đầu, 

```tex
\documentclass{article}

\usepackage[utf8]{vietnam}

\usepackage{amsthm}

\newtheorem*{theorem}{Định lý Alembert--Gauss}

\begin{document}

\begin{theorem}
    Mỗi đa thức bậc dương trên trường các số phức, có ít nhất một nghiệm phức. Ta nói rằng, trường các số phức là một trường đóng đại số. 
\end{theorem}

% Định lý . . .

\begin{theorem}
	Bla Bla . . .
\end{theorem}

\end{document}
```

thì người dùng có thể thấy, ở phần tiêu đề định lý mới đó vẫn sẽ xuất hiện "Định lý Alembert -Gauss" như lúc ban đầu. 

Lúc này đây, người dùng cần phải khai báo lại ở bên trong `name` của lệnh `\newtheorem` mới bằng một từ mới, sao cho chúng không được trùng lặp lại với `name` của lệnh `\newtheorem` đã được dùng để khai báo cho môi trường của định lý trước đó. 

Để dễ hình dung, nếu như ta khái báo định lý mới có `name` trùng với `name` của  `\newtheorem{theorem}{Định lý Alembert--Gauss}`: 

```tex
\newtheorem{theorem}{Định lý}
```

Đầy đủ lại ta được 

```tex
\documentclass{article}

\usepackage[utf8]{vietnam}

\usepackage{amsthm}

\newtheorem*{theorem}{Định lý Alembert--Gauss}
\newtheorem{theorem}{Định lý}

\begin{document}

\begin{theorem}
    Mỗi đa thức bậc dương trên trường các số phức, có ít nhất một nghiệm phức. Ta nói rằng, trường các số phức là một trường đóng đại số. 
\end{theorem}

% Định lý . . .

\begin{theorem}
	Bla Bla . . .
\end{theorem}

\end{document}
```

thì khi người dùng biên dịch thành tài liệu, hệ thống sẽ thông báo lỗi **Command \theorem already defined.** ở dòng số 8 của đoạn mã . . . (đánh số mã) trên, vì hệ thống đã ghi nhận lệnh **theorem** đã được khai báo và ta không được trùng lặp lại . 

Điều này cũng áp dụng tương tự đối với bổ đề, ..vv.. 

Ta chỉ cần đổi `name` của `\newtheorem{theorem}{Định lý}` lúc đầu thành

```tex
\newtheorem{thm}{Định lý}
```

và môi trường của định lý đó bây giờ sẽ là

```tex
\begin{thm}
	Bla Bla . . .
\end{thm}
```

Đầy đủ lại ta được: 

```tex
\documentclass{article}

\usepackage[utf8]{vietnam}

\usepackage{amsthm}

\newtheorem*{theorem}{Định lý Alembert--Gauss}
\newtheorem{thm}{Định lý}

\begin{document}

\begin{theorem}
    Mỗi đa thức bậc dương trên trường các số phức, có ít nhất một nghiệm phức. Ta nói rằng, trường các số phức là một trường đóng đại số. 
\end{theorem}

% Định lý . . .

\begin{thm}
	Bla Bla . . .
\end{thm}

\end{document}
```

---

#### Ý thứ . . . chấm năm: Lưu ý khi sử dụng cách trình bày tên tác giả định lý này

>[!NOTE]
>Chỉ nên sử dụng cách trình bày tên tác giả trên, với các bài viết mang thiên hướng . . . (như nào). Đối với việc người dùng viết nhiều hơn các định lý, thậm chí là bài viết có chia mục lục rõ ràng, thì điều này sẽ gây rắc rối nếu như có nhiều hơn khoảng . . . (? số lượng) các tác giả, ghi chú về định lý đó. Người viết sẽ trình bày rõ hơn về nguyên nhân và cách khắc phục ngay các phần tiếp theo của bài học đây.    

. . . Để dễ hình dung, ta xem qua các ví dụ sau. 

---

### Ý thứ . . . : Viết nhiều hơn một định lý 

##### Ý thứ . . . : Cùng định lý   

Ở ví dụ . . . trên ta chỉ viết một định lý như là một ví dụ mở đầu. Tất nhiên, trong các tài liệu học, bài báo, ..vv.. ta có thể viết nhiều hơn một hoặc hai định lý khác nhau một cách dễ dàng cũng từ việc ta đã khai báo chúng ở lệnh `\newtheorem` và vẫn có thể tiếp tục sử dụng môi trường từ lệnh khai báo đó. 

```tex
\documentclass{article}

\usepackage[utf8]{vietnam}

\newtheorem{theorem}{Định lý}

\begin{document}

\begin{theorem}
	Nội dung định lý 1 . . . 
\end{theorem}

\begin{theorem}
	Nội dung định lý 2 . . . 
\end{theorem}

\end{document}
```

Hệ thống sẽ tự động cập nhật theo thứ tự từ 1 (mặc định) đến số lượng định lý có trong phần soạn thảo latex. 

##### Ý thứ . . . : Khác định lý 

Tuy vậy, khi ta viết chẳng hạn một "định nghĩa" mới 

```tex
\documentclass{article}

\usepackage[utf8]{vietnam}

\newtheorem{theorem}{Định lý}
\newtheorem{definition}{Định nghĩa}

\begin{document}

\begin{theorem}
	Nội dung định lý 1 . . . 
\end{theorem}

\begin{theorem}
	Nội dung định lý 2 . . . 
\end{theorem}

\begin{definition}
	Nội dung định nghĩa 1
\end{definition}

\end{document}
```

hoặc chèn vào giữa hai định lý kể trên 

```tex
\documentclass{article}

\usepackage[utf8]{vietnam}

\newtheorem{theorem}{Định lý}
\newtheorem{definition}{Định nghĩa}

\begin{document}

\begin{theorem}
	Nội dung định lý 1 . . . 
\end{theorem}

\begin{theorem}
	Nội dung định lý 2 . . . 
\end{theorem}

\begin{definition}
	Nội dung định nghĩa 1
\end{definition}

\end{document}
```

Khi biên dịch sang trang tài liệu, chúng ta có thể thấy rằng hệ thống không tự động cập nhật số thứ tự theo một cách tuyến tính 1,2,3 gồm cả định lý, định nghĩa trên. Mà thay vào đó, các số thứ tự lại đánh tuyến tính theo riêng lẻ tùy thuộc vào việc môi trường mà bạn sử dụng từ lệnh khai báo ở  `\newtheorem`. 

(? Ảnh điều ta đang nghĩ, nhưng thực tế.)

. . . 

---

### Ý thứ . . . : Viết kèm theo tên gọi định lý đó  

#### Ý thứ hai chấm một: Cách viết

Bên cạnh môi trường viết tiên đề, định nghĩa, định lý , ..vv.. mà ta khai báo bằng lệnh `\newtheorem`, ta có thể thêm tên tác giả gốc, hoặc ghi chú (? hmmm) thêm về tiên đề, định nghĩa, định lý , ..vv.. đó. 

Ở **định lý 1** mà ta đã trình bày và giới thiệu trên là định lý cơ bản của đại số (_the Fundamental Theorem of Algebra_) hay còn được gọi là định lý Alembert - Gauss, được do chính nhà toán học ... đưa ra, . . . (? kèm theo lịch sử của định lý đó) bằng cách thêm nội dung vào bên trong dấu ngoặc vuông `[]` vào bên trong môi trường định lý mà ta vừa khai báo 

```tex
\begin{theorem}
[Alembert--Gauss]
    Mỗi đa thức bậc dương trên trường các số phức, có ít nhất một nghiệm phức. Ta nói rằng , trường các số phức là một trường đóng đại số. 
\end{theorem}
```

Tổng hợp đầy đủ lại ta có đoạn mã sau:

```tex
\documentclass{article}

\usepackage[utf8]{vietnam}

\newtheorem{theorem}{Định lý}

\begin{document}

\begin{theorem}
[Alembert--Gauss]
    Mỗi đa thức bậc dương trên trường các số phức, có ít nhất một nghiệm phức. Ta nói rằng, trường các số phức là một trường đóng đại số. 
\end{theorem}

\end{document}
```

#### Ý thứ hai chấm hai:  Chú ý 1 . . . 

Nếu người dùng viết . . . (? chưa biết mô tả sao) 

```tex
\begin{theorem}
    Mỗi đa thức bậc dương trên trường các số phức, có ít nhất một nghiệm phức. Ta nói rằng, trường các số phức là một trường đóng đại số. 
    [Alembert--Gauss]
\end{theorem}
```

hoặc 

```tex
\begin{theorem}

    [Alembert--Gauss]
    Mỗi đa thức bậc dương trên trường các số phức, có ít nhất một nghiệm phức. Ta nói rằng, trường các số phức là một trường đóng đại số. 
\end{theorem}
```

thì hệ thống sẽ hiểu `[Alembert--Gauss]` cũng là nội dung bên trong phần định nghĩa đó, nên sẽ không thêm chú thích bên cạnh tiêu đề định lý.

Ta chỉ cần viết lại như đã hướng dẫn ở trên và không nên khoảng cách giữa lệnh `\begin{}`, chú thích đó (? thống nhất lại thuật ngữ chính xác) bằng cách xóa đi dòng trắng đó, 

```tex
\begin{theorem}
    [Alembert--Gauss]
    Mỗi đa thức bậc dương trên trường các số phức, có ít nhất một nghiệm phức. Ta nói rằng, trường các số phức là một trường đóng đại số. 
\end{theorem}
```

hoặc thêm chú thích. 

```tex
\begin{theorem}
	% Định lý Alembert--Gauss
    [Alembert--Gauss]
    Mỗi đa thức bậc dương trên trường các số phức, có ít nhất một nghiệm phức. Ta nói rằng, trường các số phức là một trường đóng đại số. 
\end{theorem}
```

Thống nhất lại phần nội dung học này, người viết khuyến khích nên để phần mô tả đó (? kiểm tra lại thuật ngữ trình bày) bên cạnh lệnh `\begin{}` 

```tex
\begin{theorem}[Alembert--Gauss]
    Mỗi đa thức bậc dương trên trường các số phức, có ít nhất một nghiệm phức. Ta nói rằng, trường các số phức là một trường đóng đại số. 
\end{theorem}
```

---

### Ý thứ . . . : Phân biệt (?) cách trình bày của tiên đề, định nghĩa, định lý, ..vv..

(? Nêu vấn đề vì sao ta lại phải cần đi . . .  định nghĩa, định lý) 

Khai báo package: 

```latex
\usepackage{amsthm} 
```

Nhằm phân biệt được định nghĩa, định lý, ..vv.. trong trang tài liệu toán học người dùng sử dụng lệnh

```latex
\theoremstyle{stylename}
```

trong đó **stylename** gồm các kiểu cơ bản mặc định của hệ thống được tổng hợp ở bảng sau:[^2]

| stylename  | Đặc điểm và công dụng                                                                                                                                                                                          | Ví dụ                                 |
| :--------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| definition | Tiêu đề in đậm, nội dung chữ thường. Được sử dụng trong định nghĩa, điều kiện, vấn đề và đưa ra ví dụ.                                                                                                         | **Định nghĩa** 1: Nội dung định nghĩa |
| plain      | Tiêu đề in đậm, nội dung in nghiêng. Được sử dụng trong các định lý, bổ đề, hệ quả, mệnh đề và giả thuyết.                                                                                                     | **Định lý 2**: *Nội dung định lý*     |
| remark     | Tiêu đề in nghiêng, nội dung in thường. Được sử dụng trong nhận xét (remark), ghi chú, chú thích (notes), tuyên bố (annotations), trường hợp (claims), lời cảm ơn (acknowledgments) và kết luận (conclusions). | *Nhận xét 3*: Nội dung nhận xét       |

Ví dụ về stylename **definition** với . . . 

```tex

```

Ví dụ về stylename **plain** với định lý . . . 

```tex

```

Ví dụ về stylename **remark** với nhận xét về các số nguyên tố Fermat : 

```tex

```

Từ các đoạn mã trên, ta tổng hợp lại được một đoạn mã sau . . .  (? viết lại nhé) 

```tex

```

--- 

### Ý thứ . . . : Áp dụng các bài học khác vào bài học định lý (đặt lại tiêu đề sau)

Bằng cách áp dụng các bài học toán đã học vào trong môi trường khai báo định lý ..vv..
#### inline math: 

Viết ví dụ với việc viết toán học ở chế độ **inline math** vào trong định lý Bolzano - Weierstrass[^1] trong bộ môn giải tích thực một biến (real analysis): 

```tex
\documentclass{article}

\usepackage[utf8]{vietnam}

\usepackage{amsfonts}

\newtheorem{theorem}{Định lý}

\begin{document}

\begin{theorem}[Bolzano--Weierstrass]
    Tập \([0,1]\) là một tập compact trên \(\mathbb{R}\) với tôpô thông thường. (Hay nói cách khác mọi dãy \(x_{0}, x_{1}, \dots , x_{n} , \dots\) có vô hạn phần tử trong \([0,1]\) đều có thể trích ta được một dãy con hội tụ trong \([0,1]\)) 
\end{theorem}

\end{document}
```

#### display math: 

Viết ví dụ với việc viết toán học ở chế độ **display math** vào trong định lý Euler-Fermat trong bộ môn lý thuyết số: 

```tex
\documentclass{article}

\usepackage[utf8]{vietnam}

\newtheorem{theorem}{Định lý}

\begin{document}

\begin{theorem}[Fermat--Euler]
    Cho \(a\) và \(n\) là hai số nguyên tố cùng nhau. Khi đó ta có
    \[
        a^{\phi (n)} \equiv 1 \pmod{n}
    \]
\end{theorem}

\end{document}
```

#### in/display math: 

Viết ví dụ về việc viết toán học ở cả hai chế độ **inline math** và **display math** vào trong định lý Bezout trong lý thuyết số: 

```tex
\documentclass{article}

\usepackage[utf8]{vietnam}

\usepackage{amsfonts,amsthm}

\newtheorem{theorem}{Định lý}
\theoremstyle{plain}

\begin{document}

\begin{theorem}[Bezout]
    Cho \(a\) và \(b\) là hai số nguyên. Khi đó tồn tại hai số nguyên \(m,n \in \mathbb{Z}\) sao cho: 
    \[
        am + bn = \gcd(a,b)
    \]
\end{theorem}

\end{document}
```

---

#### Danh sách:  

Viết ví dụ với việc viết danh sách có thứ tự vào trong định nghĩa lắt cắt Dedekind (được tham khảo từ trang 17 cuốn giáo trình giải tích giải tích thực một biến): 

```tex
\documentclass{article}

\usepackage[utf8]{vietnam}

\usepackage{amsfonts,amssymb}

\newtheorem{definition}{Định nghĩa}

\begin{document}

\begin{definition}
    Tập con các số hữu tỉ \(a \subset \mathbb{Q}\) gọi là một lát cắt hay là một số thực nếu:
    \begin{enumerate}
        \item \(a \ne \varnothing, a \ne \mathbb{Q}\)
        \item Nếu \(p \in a\) và \(q \in \mathbb{Q}, q < p\) thì \(p \in a\)
        \item \(\forall p \in a, \exists q \in a : p <  q\) và như vậy trong \(a\) không có số lớn nhất.
    \end{enumerate}
\end{definition}

\end{document}
```

---
#### Môi trường căn chỉnh phương trình:  

. . .  

---

#### Dấu ngoặc một bên: 

Viết ví dụ về dấu ngoặc một bên với kí hiệu Legendre trong lý thuyết số: 

```tex
\documentclass{article}

\usepackage[utf8]{vietnam}

\usepackage{amsthm,amsmath} 

\newtheorem{definition}{Định nghĩa}
\theoremstyle{definition}

\begin{document}

\begin{definition}[Legendre]
    Cho \(p\) là là một số nguyên tố lẻ, \(a\) là một số nguyên thỏa mãn tính chất \(\gcd(a,p) = 1\). Khi đó kí hiệu Legendre \(\left(\frac{a}{p}\right)\) được định nghĩa như sau: 
    \[
        \left(\frac{a}{p}\right) 
        = 
        \left\{
            \begin{aligned}
                1 & \text{ nếu \(a\) là một thặng dư chính phương} \\
                -1 & \text{ nếu \(a\) không là một thặng dư chính phương}
            \end{aligned}
        \right.
    \]
\end{definition}

\end{document}
```

---

#### Chèn ảnh: 

. . . . 

--- 

## Footnote: 

[^1]: Tham khảo từ trang 60 cuốn lý thuyết số sơ cấp của thầy Châu và thầy Cường.