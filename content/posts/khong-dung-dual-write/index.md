+++
title = 'Vì sao bọn mình không dùng dual write'
date = 2026-12-29T21:15:00+07:00
draft = true
description = 'Chuyển dữ liệu form sang một DB mới, và lý do một cron chạy mỗi ngày là đủ.'
tags = ['backend', 'migration', 'database']
+++

Mình nhận lại một bản thiết kế đang làm dở: chuyển dữ liệu form từ hệ thống cũ sang hệ thống mới. Trong đó có sẵn dual write, tức là mỗi lần user ghi thì ghi luôn vào cả hai nơi. Lúc đầu mình chưa hiểu hết, nên cứ để nguyên.

Mấy vòng review đầu không ai thấy vướng. Tới khi một reviewer đọc kỹ, dual write bị cắt khỏi phase 1. Lý do là nó chỉ để xử lý form mới, mà lúc đó client vẫn đọc và ghi hoàn toàn ở chỗ cũ. Việc phải làm trước là chứng minh dữ liệu chuyển sang có đúng không.

Bài này kể vì sao cắt như vậy là đúng, và vì sao tới phase 2, khi client thật sự chuyển sang chỗ mới, bọn mình vẫn không cần tới nó.

Nói gọn trong một câu: **dual write chỉ cần khi bạn không đảm bảo được dữ liệu mới kịp có ở DB mới trước lúc chuyển xong dữ liệu cũ.**

## Bối cảnh

Để dễ theo dõi, bài này chỉ cần bốn object:

- **Template:** mẫu form.
- **Question:** các câu hỏi trong một template.
- **Submission:** một lần user điền template.
- **Answer:** câu trả lời cho từng question trong submission đó.

Bốn object này đang nằm ở hai service, mỗi bên một DB và một cách lưu riêng. Mình gọi là v1 (cũ) và v2 (mới).

![Bốn object Template, Question, Submission và Answer có ở cả v1 và v2. Dữ liệu đi từ v1 sang v2 qua luật chuyển.](object.svg)

Ở v1, muốn có template mới thì phải nhờ dev. V2 cho user tự làm việc đó, nên mọi thứ về form được gom về v2. Luồng xem và sửa submission cũ vẫn đang sống, nên không thể để yên dữ liệu ở v1. Nói thẳng ra, đây là trả nợ kỹ thuật.

Vài ràng buộc ảnh hưởng tới thiết kế:

- App và web gọi qua một lớp BFF (backend for frontend). Hơn 10 API phải đổi bên trong BFF, còn app và web vẫn gọi như cũ.
- Cùng là question nhưng hai bên lưu khác nhau, ví dụ nhóm câu hỏi dạng lưới. Vì vậy không chép thẳng được mà phải có luật chuyển.
- App cho điền form offline, có mạng mới gửi lên.
- Dữ liệu không lớn, traffic ghi thấp.

## Dual write nằm ở đâu trong một migration

Một migration kiểu này thường đi qua bảy bước. Đây là khung chung mình tự gom lại, không phải chuẩn của riêng ai:

![Bảy bước của một migration. Phase 1 lo bước 2 tới 4, phase 2 lo bước 5 và 6. Dual write là một lựa chọn ở bước 3.](bay-buoc.svg)

Dual write chỉ là **một trong các cách** làm bước 3: giữ cho dữ liệu mới cũng sang được chỗ mới trong lúc đang chép dữ liệu cũ. Nhìn như vậy thì câu hỏi không còn là "có dual write chưa", mà là "bước 3 ở hệ này cần gì".

## Vì sao ai cũng nghĩ tới dual write

Vì nó trực quan. Trong code, nó trông như thêm một lệnh ghi. Các bài viết nổi tiếng cũng dùng: [Stripe](https://stripe.com/blog/online-migrations) mở đầu quy trình bốn bước của họ bằng dual write, để chuyển dần đường đọc rồi đường ghi mà không phải dừng dịch vụ.

Cái giá thì khó thấy hơn. Hai DB không chung transaction, nên có lúc ghi được bên này mà lỗi bên kia. Đây là [dual-write problem](https://www.confluent.io/blog/dual-write-problem/), và thử lại trong code không giải quyết được hết. Hai request sửa cùng một form còn có thể tới hai DB theo thứ tự khác nhau.

Riêng ở hệ của bọn mình còn thêm một khoản: phải tìm và sửa **mọi** đường ghi vào v1, gồm API, batch job, công cụ admin và cả những lần chạy SQL tay. Sót một đường là lệch dữ liệu.

## Mỗi phase chỉ gánh một loại rủi ro

Bản thiết kế đầu có ba đường cùng đưa dữ liệu sang v2: job chép dữ liệu cũ, cron đồng bộ phần mới đổi, và dual write. Nếu dữ liệu lệch, mình sẽ không biết là do luật chuyển sai hay do ghi lỗi một bên.

Vì vậy bọn mình chia lại:

- **Phase 1:** làm cho v2 chứa đúng dữ liệu của v1. Client không bị ảnh hưởng gì.
- **Phase 2:** chuyển client sang v2. Phase này có bản thiết kế riêng.

![Phase 1: client vẫn đọc và ghi ở v1, cron chép sang v2, có job đối chiếu. Phase 2: BFF chuyển cả đọc lẫn ghi sang v2.](hai-phase.svg)

## Phase 1: một cron thay cho dual write

Mỗi ngày, cron quét các bản ghi v1 vừa đổi theo `updated_at`, đổi sang dạng v2 rồi ghi vào DB mới. Chạy lại nhiều lần vẫn an toàn. Trễ một ngày cũng không sao, vì chưa ai đọc v2.

Khác biệt quan trọng là cron **đọc từ một nguồn chuẩn** rồi đẩy sang, chứ không ghi hai nơi cùng lúc. Lần chạy này lỗi thì lần sau chạy lại, v1 vẫn là bản đúng. Có thể coi nó như một kiểu CDC (change data capture) làm bằng tay.

Cách này chỉ đúng khi không có thay đổi nào lọt lưới. Bọn mình dựa vào ba điều kiện:

| Điều kiện | Nếu thiếu thì sao |
|---|---|
| Bảng nào cũng có trigger cập nhật `updated_at` | Dữ liệu đổi mà thời gian không đổi, cron không thấy |
| Chỉ xóa mềm | Bản ghi biến mất khỏi bảng, cron không biết để xóa theo |
| Transaction ngắn, form ít người ghi lúc cron chạy | Bản ghi mang thời gian cũ nhưng commit sau khi cron đã quét qua |

Nếu bạn định làm theo, hãy kiểm ba điều này trước. Thiếu một cái là cron bỏ sót mà không báo gì.

## Làm sao biết dữ liệu đúng

Đếm số bản ghi hai bên thì chưa đủ. Bọn mình viết thêm một job đối chiếu: đọc bản ghi ở v2, dựng ngược lại thành dạng v1, rồi so với bản gốc.

![Luật xuôi chuyển v1 sang v2, luật ngược dựng lại v1 từ v2, sau đó so với bản v1 gốc và báo chỗ lệch.](doi-chieu.svg)

Job này chỉ đọc và báo lệch, không tự sửa gì. Dev xem từng chỗ rồi sửa tay.

Kết quả trên staging: không có lỗi nào do luật chuyển. Chỗ lệch còn lại là dữ liệu rác, không được tạo ra từ luồng chuẩn. Bọn mình cũng phân tích dữ liệu production và không thấy ca nào lạ.

Loại lỗi mình sợ nhất là lỗi im lặng: form vẫn mở được, không gì gãy, nhưng nội dung sai. Job đối chiếu cũng có điểm mù ở đây. Nếu luật xuôi và luật ngược cùng sai một kiểu, hai cái sai triệt tiêu nhau và job vẫn báo khớp. Vì vậy vẫn cần người mở form hai bên ra xem.

## Phase 2: suýt nữa thì quay lại dual write

*Lúc viết bài này, phase 2 đã chốt thiết kế nhưng chưa chạy trên production. Phần dưới là lý do chọn, chưa phải kết quả.*

Khi client bắt đầu đọc v2, dual write quay lại bàn. Lúc này nó nghe hợp lý hơn hẳn, và chính mình lúc đầu cũng nghiêng về nó. Team có hai phương án:

1. **Dual write**, rồi chuyển dần client sang v2.
2. **Chuyển hẳn**: đọc và ghi cùng sang v2 một lúc.

Mình đổi ý khi cố trả lời câu hỏi: dual write ở đây sinh ra để làm gì? Reviewer cũng hỏi một câu tương tự: nếu nó chỉ để xử lý form mới, vậy khác gì một cron chạy vài giây một lần?

Nó cần khi việc chép dữ liệu cũ kéo quá dài, dữ liệu mới cứ sinh ra mà không kịp có ở chỗ mới. Bọn mình không ở trong tình huống đó. Dữ liệu nhỏ nên chép nốt rất nhanh, và cron đã bắt được mọi thay đổi.

| | Dual write | Chuyển hẳn |
|---|---|---|
| Ghi lỗi một nửa | Có thể xảy ra ở mỗi lần ghi | Không có, mỗi request chỉ ghi một nơi |
| Ghi xong đọc lại ngay | Dễ thấy bản cũ nếu ghi một bên, đọc một bên | Luôn cùng một bên |
| Form tạo mới | Hai bên tự đánh số, một form có hai ID | Một ID |
| Quay về v1 | Dễ hơn, v1 vẫn nhận đủ dữ liệu | Khó, v1 thiếu phần mới |
| Khi dữ liệu lệch | Phải tìm xem bên nào đúng | Dựng lại từ audit log ở BFF |

Hàng "ghi xong đọc lại ngay" có sức nặng lớn với bọn mình, vì user lưu form xong là xem lại luôn.

Hàng "quay về v1" là cái giá thật của phương án 2. Bọn mình chấp nhận nó một cách có chủ ý: đã có người ghi vào v2 thì không trông vào việc bật tắt cờ để quay về, vì cờ chỉ đổi được đường gọi, không đổi được dữ liệu. Đổi ID qua lại giữa hai bên cũng rất rắc rối. Đổi lại, phần kiểm thử trước khi chuyển phải kỹ hơn nhiều.

Cuối cùng phương án 2 được chọn.

## Khi nào quyết định này phải đổi

Phần này là suy luận, bọn mình chưa gặp:

- **Dữ liệu lớn hơn rất nhiều.** Chép mất nhiều ngày thì dữ liệu mới không kịp có ở v2.
- **Traffic ghi cao hơn rất nhiều.** Quá nhiều request rơi đúng lúc chuyển, soi log bằng tay không xuể.
- **Bắt buộc phải quay về được.** Khi đó v1 phải luôn đủ dữ liệu, và dual write là một cách để có điều đó.

Lúc đó người ta thường đọc log thay đổi của DB cũ (CDC), hoặc dual write kèm chép dữ liệu cũ như Stripe.

Câu chuyện của [Discord](https://discord.com/blog/how-discord-stores-trillions-of-messages) cũng cho thấy tốc độ chép quan trọng thế nào. Kế hoạch ban đầu của họ là dual write dữ liệu mới, còn dữ liệu cũ chép dần phía sau, dự kiến mất ba tháng. Sau khi viết lại công cụ chép và rút xuống còn chín ngày, họ bỏ kiểu chia theo mốc thời gian để chuyển tất cả một lần.

## Ba câu nên tự hỏi

Dual write không sai. Nó là công cụ cho một vấn đề cụ thể, và bọn mình không có vấn đề đó. Lần sau gặp một migration, mình sẽ hỏi ba câu này trước:

1. Đang có ai đọc DB mới không?
2. Chấp nhận dữ liệu cũ trong bao lâu?
3. Dữ liệu mới có kịp sang DB mới trước lúc chuyển không?

Nếu chưa ai đọc, hoặc dữ liệu mới vẫn kịp sang, thì một cron và một job đối chiếu có thể là đủ.

Bài sau mình sẽ kể về lúc chuyển client: hai dãy ID bị trùng nhau, và những form được điền offline từ trước khi chuyển.
