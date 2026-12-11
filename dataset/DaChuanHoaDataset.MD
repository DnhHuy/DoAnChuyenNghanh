1. Tóm tắt nhanh
Dataset ban đầu gồm hai file riêng theo nguồn: real.tsv (bài báo thật) và fake.csv (tin giả). Sau khi xử lý, dữ liệu được gộp lại và chia thành ba tập: train, val và test, để model được huấn luyện, điều chỉnh và đánh giá một cách đáng tin cậy.
Bộ file cuối cùng gồm 4 file:
File
Nội dung
Dùng để làm gì
train.csv
38,860 mẫu (80%)
Huấn luyện model
val.csv
4,856 mẫu (10%)
Theo dõi trong lúc train, chọn epoch và siêu tham số
test.csv
4,858 mẫu (10%)
Đánh giá cuối cùng và chạy XAI
dataset_final.csv
Toàn bộ 48,574 mẫu
Bản gốc đầy đủ để lưu trữ, tra cứu, thống kê
Mỗi file train/val/test có hai cột: text (văn bản đã tách từ, dùng thẳng cho PhoBERT) và label (1 = real, 0 = fake). Riêng dataset_final.csv có thêm cột text_raw (văn bản chưa tách từ, để đọc và hiển thị khi làm XAI) và cột split (cho biết mẫu thuộc tập nào).
2. Vì sao phải chia thành train / val / test
Nếu dùng toàn bộ dữ liệu để train rồi đo kết quả trên chính dữ liệu đó, model có thể chỉ "học thuộc" và cho điểm rất cao nhưng thất bại với dữ liệu mới. Vì vậy dữ liệu được tách thành ba phần với ba nhiệm vụ khác nhau.
Tập train (80%)
Đây là dữ liệu model học trực tiếp. Trọng số của PhoBERT, CNN và BiLSTM được cập nhật dựa trên tập này.
Tập val (10%)
Model không học trực tiếp từ tập này, nhưng bạn dùng kết quả trên nó để đưa ra quyết định, ví dụ:
• Dừng train sớm khi val loss bắt đầu tăng (early stopping, chống overfitting).
• Chọn checkpoint tốt nhất.
• So sánh các cấu hình: learning rate, dropout, số filter CNN, số unit BiLSTM...
Vì các quyết định này dựa vào val nên điểm trên val hơi lạc quan hơn thực tế. Đó là lý do cần thêm tập test.
Tập test (10%)
Tập này chỉ được dùng một lần duy nhất ở cuối để báo cáo kết quả (accuracy, F1, AUC...). Vì model và các quyết định của bạn chưa từng "nhìn thấy" nó, điểm trên test phản ánh sát nhất hiệu năng thật. Tập test cũng là nơi nên chạy XAI (LIME/SHAP...), vì ta cần giải thích dự đoán trên dữ liệu model chưa từng gặp.
3. Vì sao không còn dùng riêng real.csv và fake.csv
Hai file gốc là dữ liệu thô theo từng nguồn, mỗi file chỉ có một lớp. Chúng không phù hợp để train trực tiếp vì:
1.  Model cần thấy cả hai lớp trong cùng một tập. Nếu train bằng một file và test bằng file còn lại, model chưa từng thấy lớp kia.
2.  Cần chia có phân tầng (stratified). Mỗi tập phải có tỉ lệ real/fake giống nhau (khoảng 50/50), nếu không điểm đánh giá sẽ bị méo.
3.  real.tsv gốc có vấn đề về chất lượng. Real là các bài báo dài trung vị 765 từ, trong khi fake là các câu ngắn trung vị 29 từ, nên model có thể phân loại chỉ dựa vào độ dài. Bài real còn chứa rác quảng cáo và phần chân trang. Dữ liệu đã được cắt đoạn, ghép phân phối và làm sạch, nên không nên quay lại dùng file gốc.
4. Cách chia ở đây khác chia ngẫu nhiên thông thường
Dataset có nhiều mẫu gần giống nhau (near-duplicate). Ví dụ nhiều câu fake có cùng một khuôn câu và chỉ khác tên cơ quan ("...của gan", "...của phổi", "...của da"). Nếu chia ngẫu nhiên, một câu có thể nằm ở train còn biến thể của nó nằm ở test, khiến model "đoán đúng" nhờ đã gặp câu tương tự và điểm test cao giả tạo.
Vì vậy việc chia được làm theo nhóm: các mẫu có độ giống nhau từ 85% trở lên luôn nằm cùng một tập. Kết quả kiểm tra: 0 cặp mẫu giống nhau (≥85%) nằm ở hai tập khác nhau. Việc chia vẫn giữ tỉ lệ real/fake cân bằng trong từng tập.
Tập
Fake
Real
Tổng
train
19,443
19,417
38,860
val
2,429
2,427
4,856
test
2,430
2,428
4,858
5. Vai trò của từng file
train.csv
• Dùng để huấn luyện (model.fit).
• Có thể dùng để tính tham số tiền xử lý (ví dụ từ điển, trọng số lớp) nhưng không được dùng thông tin từ val/test.
val.csv
• Dùng để đánh giá sau mỗi epoch, bật early stopping và chọn checkpoint tốt nhất.
• Dùng khi tinh chỉnh siêu tham số.
• Không dùng để báo cáo kết quả cuối cùng.
test.csv
• Chỉ chạy đánh giá một lần sau khi đã chốt toàn bộ cấu hình model.
• Dùng làm dữ liệu cho phân tích XAI và phân tích lỗi (các mẫu model đoán sai).
• Tuyệt đối không dùng để chọn model hay chỉnh siêu tham số.
dataset_final.csv
• Bản tổng hợp đầy đủ, gồm cả text_raw và split, dùng để lưu trữ và thống kê.
• Dùng khi cần đọc văn bản gốc (chưa tách từ), ví dụ hiển thị kết quả XAI cho người đọc.
• Không dùng trực tiếp để train. Nếu muốn dùng, hãy lọc theo cột split.
6. Cách dùng trong Colab
import pandas as pd

train = pd.read_csv("train.csv")
val   = pd.read_csv("val.csv")
test  = pd.read_csv("test.csv")

# text: văn bản đã tách từ (đưa vào tokenizer PhoBERT)
# label: 1 = real, 0 = fake
print(train.label.value_counts(), val.label.value_counts(), test.label.value_counts())
Nếu bạn muốn dùng một file duy nhất, có thể lọc theo cột split (đúng trước khi tokenize):
df = pd.read_csv("dataset_final.csv")
train, val, test = (df[df.split == s] for s in ("train", "val", "test"))
