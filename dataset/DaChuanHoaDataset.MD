Ba tập này phục vụ ba mục đích khác nhau khi huấn luyện:

Train (80%): model học trên tập này.
Val (10%): dùng trong lúc train để theo dõi overfitting, chọn epoch tốt nhất (early stopping) và chỉnh siêu tham số (learning rate, dropout...). Vì bạn dùng kết quả val để đưa ra quyết định nên model đã "gián tiếp nhìn thấy" tập này.
Test (10%): chỉ dùng một lần ở cuối để đo hiệu năng thật. Vì không tham gia vào bất kỳ quyết định nào nên con số này mới đáng tin.

Nếu chỉ có train và test, bạn sẽ phải chọn epoch hay siêu tham số dựa trên test, khiến điểm test cao hơn thực tế. Tập test cũng là dữ liệu bạn dùng cho XAI để giải thích dự đoán trên mẫu model chưa từng thấy.

Vì sao không dùng riêng real.csv và fake.csv nữa

Hai file đó là dữ liệu thô theo nguồn, mỗi file chỉ chứa một lớp. Chúng không dùng trực tiếp để train được vì:

Model cần cả hai lớp trong cùng một tập. Nếu train trên một file và test trên file kia thì model chưa bao giờ thấy lớp còn lại.
Việc chia phải được stratify theo nhãn. Mỗi tập phải có tỉ lệ real/fake giống nhau (ở đây là 50/50). Chia riêng từng file thì khó kiểm soát điều này.
real.tsv gốc không còn dùng được. Các bài báo dài đã được cắt thành đoạn và ghép phân phối với fake (độ dài, chữ số, dấu câu...). Dùng lại file gốc sẽ đưa vấn đề chênh lệch độ dài quay lại.
