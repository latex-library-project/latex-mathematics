# 2026-10-18

## Vấn đề 1.18.10.26: 

Phân tách đoạn mã cho người đọc dễ hình dung, rồi mới tổng quát đầy đủ các đoạn mã.

Ví dự ở bài học [Tiên đề, định nghĩa,..vv..](/Lecture%20notes%20math/Tiên%20đề,%20định%20nghĩa,%20định%20lý,..vv...md), khi ta muốn viết tiêu đề định nghĩa, định lý bằng tiếng Việt, thì ta cần phải khai báo package ngôn ngữ Việt Nam, sau đó sửa lại từ từ định nghĩa, định lý ở phần `text`. 

Thay vì chỉ giải thích không như vậy, ta cần chèn thêm đoạn mã chỗ mình sửa 

```tex
% --- CẤU HÌNH GÓI & MÔI TRƯỜNG ---
% Sử dụng gói vietnam để hỗ trợ gõ tiếng Việt tốt hơn trong LaTeX
\usepackage[utf8]{vietnam}

% Khai báo môi trường Định lý và Định nghĩa bằng tiếng Việt
\newtheorem{theorem}{Định lý}
\newtheorem{definition}{Định nghĩa}
```

Sau đó mới đưa về chung cả đoạn mã lớn. 

```tex
	\documentclass{article}
	
	% --- CẤU HÌNH GÓI & MÔI TRƯỜNG ---
	% Sử dụng gói vietnam để hỗ trợ gõ tiếng Việt tốt hơn trong LaTeX
	\usepackage[utf8]{vietnam}
	
	% Khai báo môi trường Định lý và Định nghĩa bằng tiếng Việt
	\newtheorem{theorem}{Theorem}
	\newtheorem{definition}{Definition}
	
	\begin{document}
	
	% ==========================================
	% SECTION: ĐỊNH LÝ GAUSS - WANTZEL
	% ==========================================
	\begin{theorem}[Gauss--Wantzel]
	% Nội dung định lý về điều kiện dựng hình đa giác đều bằng thước và compa
	Việc chia đường tròn thành $n$ phần bằng nhau bằng thước kẻ và compa là khả thi khi và chỉ khi
	% Công thức toán dạng khối (display style)
	\[
	n = 2^k \cdot p_1 \cdot p_2 \dots p_t
	\]
	% Giải thích các tham số trong công thức (k có thể bằng 0 nên dùng số nguyên không âm)
	trong đó $k$ là một số nguyên dương và $p_1, p_2, \dots, p_t$ là các số nguyên tố Fermat phân biệt.
	\end{theorem}
	
	% ==========================================
	% SECTION: ĐỊNH NGHĨA SỐ NGUYÊN TỐ FERMAT
	% ==========================================
	\begin{definition}[Số nguyên tố Fermat]
	% Khai báo dạng tổng quát của số Fermat
	Một số nguyên có dạng 
	\[
	F_n = 2^{2^n}+1 
	\]
	% Điều kiện để một số Fermat trở thành số nguyên tố Fermat
	được gọi là số nguyên tố Fermat nếu kết quả $F_n$ tính được là một số nguyên tố.
	\end{definition}
	
	\end{document}
```

Thì đây chính là vấn đề mà mình nêu lên và cần chỉnh sửa lại ở các bài viết.  


# 2026-10-31: 

## Vấn đề 1.31.10.26: 

Plain TeX, ConTeXt, XeTeX, LuaTeX, fonts, graphics, ..vv.. 

Chúng là gì ? ...

## Vấn đề 2.31.10.26: 

Ở các phần bài học toán luôn có những kết nối nhất định để mở ra bài học mới. Tất nhiên ta sẽ không thể học những phần kiến thức mới, nếu như ta không nền tảng vũng chắc trước đó để làm bệ phóng cho việc hiểu những cái mới, đó có thể là một bài học mới nhằm mở rộng các kiến thức đã biết trước đó, hoặc cũng có thể thay đổi lại một quan điểm cũ bằng một quan điểm mới, đầy chặt chẽ, tinh gọn, xúc tích hơn. 

Tất nhiên, ta sẽ không thể hiểu được quan điểm mới nếu như ta chưa từng đi qua những vấn đề sai lầm xưa cũ. Điều đó sẽ giúp ta phát triển hơn trên con đường tư duy về LaTeX. 

Dù vậy, mới hay cũ đều có những ưu và nhược của nó, nó bổ sung cho nhau, làm mở rộng trên chính nhu cầu của người dùng, hơn là sẽ sẵn sàng triệt tiêu, bệ hạ nhau. Điều này phụ thuộc vào cách bạn suy nghĩ theo tiêu chí của bản thân, và chọn sao cho phù hợp với bạn, cho nhiều vấn đề khác nhau. 

Ở mỗi phần bài học mới trong latex, tôi đều cố gắng đưa ra lại những phần kiến thức đã học để giúp mọi người không phải bị bỡ ngỡ hay cố gắng xoay sở nhảy qua lại kiến thức, nhằm tiết kiệm việc học latex nhất có thể đến người học. 

Chỉ là, tôi nên tổng hợp quá trình đó ở trước, giữa hay sau phần bài học mới latex đó ?

---

# 2026-11-09: 

## Vấn đề 1.09.11.26: 

Ở mỗi bài học tôi trình bày dài lê thê, tôi nên tóm tắt, cô đọng, xúc tích lại kiến thức của phần bài học đó. 

Điều này rất quan trọng phải không ? 

--- 

# 2026-11-22: 

## Vấn đề 1.22.11.26: 

Các ví dụ toán học được trình bày chính về toán học thuộc về lĩnh vực thiên văn học cũng như các ngành con của toán học là đại số và giải tích.

Còn nếu thấy công thức toán học nào nằm ngoài các lĩnh vực đã nêu trên mà bản thân mình cảm thấy hay, thú vị về cách viết sang LaTeX, mình cũng sẽ cân nhắc trình bày. 

--- 

# 2026-12-01: 

## Vấn đề 1.01.12.26: 

Roadmap dự án thư viện latex này: 

+ Latex 30p (trình bày các kĩ thuật cơ bản nhằm giúp người học hình dung trực quan được latex nhằm trả lời được mức cơ bản cho câu hỏi vì sao lại là latex, những ứng dụng của soạn thảo latex qua các lớp tài liệu như viết bài báo ngắn, bài luận, tạp chí, sách, tạo bài thuyết trình)

+ Tiếp theo là trả lời cho câu hỏi khi nào thì nên sử dụng latex ? Một số ứng dụng của latex bên ngoài soạn thảo chính (vì dụ như viết công thức toán học ở web bằng thư viện Mathjax hoặc KaTeX qua Obsidian, Markdown, Manim (thông qua bên mã nguồn mở MikTeX nữa) ..vv..) điều này rất tốt trong việc ghi chú các bài học kĩ thuật viết toán. 

+ Lời khuyên khi học latex: học cơ bản, đủ dùng trc để biết viết toán học vào các ứng dựng trên, hơn nữa nên tập trung phát triển nhiều kĩ năng quan trọng khác nữa, thay vì chỉ tập trung loay hoay tìm các công cụ viết như học cách học (giúp người học có thể tự tiếp tục nghiên cứu, tra cứu, suy nghĩ, tự tham khảo cách trình bày, cách học latex ở mọi nơi và chắt lọc lại tinh túy nhất có thể dành cho bản thân), kĩ năng viết (điều này trả lời cho câu hỏi chúng ta nên sử dụng latex ở đâu trong lộ trình tạo ra sản phẩm cuối cùng là bài viết, cũng giống như các phần mềm viết khác, thậm chí bạn cũng có thể viết nháp bằng gg docs thân quen r biên soạn lại latex gửi cho các bên tổ chức như nhà trường, nhà xuất bản).

+ Có cách nào viết bằng ngôn ngữ đánh dấu cơ bản rồi biên dịch sang LaTeX nhanh ko ? (hiện tại mình chỉ mới biết R (tuy vậy cx chỉ nên sử dụng ở mức biên soạn là chính), pandoc (rất ngon nghẻ nhé)) 

+ Các trình soạn thảo latex (thống nhất với nhau trình soạn thảo sẽ thực hành các bài học, cũng như nếu phải cộng tác viết). Hiện tại mình sẽ hướng đến sử dụng Overleaf toolkit như là ví dụ khởi đầu cho trình soạn thảo để viét latex.

+ Quản lý mã nguồn TeX (nếu chỉ cá nhân thì cứ phang các trình soạn thảo trên mà viết và lưu trữ trực tuyến ở đó luôn, còn hợp tác, chia sẻ thì cần đến Git, Github).

+ Ưu và nhược của latex. 

. . . (còn những điều gì nữa viết sau)

+ Sau đó là giảng dạy chuyên sâu có chủ đích (ở đây là thông dụng và phổ biến trong việc sử dụng latex) gồm: Cấu trúc soạn thảo, cấu trúc thư mục, cấu trúc các lệnh, soạn thảo văn bản thông thường (xuống dòng, in đậm, in nghiêng, tiêu đề mục, ..vv..), soạn thảo toán học.

---

# 2026-12-03: 

## Vấn đề 1.03.12.26: 

Render mã tex bằng github. 

## Vấn đề 2.03.12.26: 

Trình soạn thảo latex bằng Visual Studio Code. 

--- 

# 2026-12-04: 

## Vấn đề 1.04.12.26: 

Hướng dẫn người học cách đọc, phân tích mã LaTeX 

Đây là bài học quan trọng và cần thiết khi tham khảo mã nguồn latex từ nhiều kho và cả khi bạn sử dụng chat bot. 

## Vấn đề 2.04.12.26: 

Về dự án: Cách quản lý, đặt tên folder, file dự án. 

Hiện tại cách mình quản lý và đặt tên dự án đang bị lủng củng, khiến bản thân mình cảm thấy gặp khó khăn trong việc quản lý dự án. 


## Vấn đề 3.04.12.26: 

Về đối tượng chỉnh sửa: Biết mình biết ta và lẫn thk kia.

Sẽ thật dễ dàng nếu chúng ta hợp tác, viết và quản lý dự án cùng đồng bộ trình soạn thảo. Nhưng sẽ là thật khó khăn, nếu như bạn thì biết viết latex còn người kia chỉ biết sử dụng Word. Đây là điều ta nên tìm cách giải quyết sao hòa thuận công việc với nhau.

## Vấn đề 4.04.12.26:

Những lợi thế và bất lợi để viết trực tiếp trong LaTeX.

Tham khảo từ: https://tex.stackexchange.com/revisions/20e403a0-6686-422f-ab46-a63de6d12c83/view-source 

## Vấn đề 5.04.12.26: 

Những thói quen xấu khi viết latex cần tránh. 

Tài liệu tham khảo: 

\[1]: https://thinkscience.co.jp/en/articles/LaTeX-habits-to-avoid

---

# 2026-12-05: 

## Vấn đề 1.05.12.26: 

Thiết kế lại bộ khung dự án. 

Cụ thể trong một bài học ta cần thống nhất cách viết, trình bày, những phần quan trọng khác như tài liệu tham khảo, ..vv..

Dự án vừa hướng đến nhiều đối tượng nên sẽ thống nhất cách phân loại và trình bày theo hướng đối tượng đó. 

Ví dụ, như trong mùa hè năm sau, nếu dạy latex cho thk con thanh truck, thì về cơ bản thk con học về bên vật lý, nên sẽ trình bày nội dung chẳng hạn như phần toán học sao cho dễ dàng khơi gợi có liên quan đến vật lý, tạo hưng phấn (?) cho thk con nó học.

Với xây dựng lộ trình sao cho phù hợp từng cấp độ học để dễ dàng theo dõi, trực quan lộ trình phát triển, tìm tòi thêm về latex.  

---

# 2026-12-09: 

## Vấn đề 1.09.12.26: 

Các lớp mà mình quan tâm hiện tại (đa nhắc rất nhiều, tuy vậy bây giờ cần thống nhất với nhau lại):

+ article (học cơ bản, homework, CV (để sau)). 
+ report (lectures, báo cáo)
+ beamer (thuyết trình)  
+ exam (để tạo đề thi)  

---

# 2026-12-14: 

## Vấn đề 1.14.12.26: 

Các chủ đề toán học ngâm lâu dài: 
+ Đánh số phương trình (tham chiếu chéo phương trình)
+ Căn chỉnh phương trình
+ Viết phương trình dài (chung chủ đề với căn chỉnh phương trình)
+ Phông chữ toán học 
+ Định lý , định nghĩa, ..vv.. 
+ Tikz 
+ Macro 
+ Màu trong toán học 
+ Hàm và toán tử trong toán học 

# 2026-12-16:

## Vấn đề 1.16.12.26: 

Tham khảo bài viết về ma trận đây hợp để chuyển sang mã tex

+ https://profoundphysics.com/christoffel-symbols-a-complete-guide-with-examples/
+ https://nhigham.com/2021/03/23/what-is-a-companion-matrix/

# 2026-12-24: 

## Vấn đề 1.24.12.26: 

Không điều gì quan trọng hơn là học cách học, các chủ đề latex thật sự rất rộng, và bản thân các tài liệu trình bày thường cố gắng bao quát chúng, nhưng cũng chỉ có thể tóm gọn lại, mà không thật sự đi sâu vào các chi tiết của chúng. Còn với các tài liệu, . . . thì đôi khi sẽ rất khó với những người bắt đầu, gây ra sự cảm giác choáng ngợp ban đầu, vì bản thân người mới không biết nên phải bắt đầu từ đâu, với công cụ soạn thảo mới này. 

Có một số cấu trúc rất quen thuộc dù bạn soạn thảo văn bản bằng phần mềm nào đi chăng nữa thì chúng vẫn sẽ xuất hiện. 