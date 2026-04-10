# Zh-Vi-Translation
# Trung-Viet Machine Translation with LLM Fine-tuning

Dự án này tập trung vào việc xây dựng và tối ưu hóa mô hình dịch thuật máy (Machine Translation) cho cặp ngôn ngữ Tiếng Trung (ZH) - Tiếng Việt (VI). Dự án sử dụng các kỹ thuật tiên tiến để tinh chỉnh (Fine-tuning) mô hình ngôn ngữ lớn, giúp cải thiện độ chính xác và tính tự nhiên của bản dịch.

## 🚀 Đặc điểm kỹ thuật
- **Kiến trúc**: Sử dụng thư viện `transformers` của Hugging Face làm nền tảng.
- **Kỹ thuật Fine-tuning**: Áp dụng **LoRA (Low-Rank Adaptation)** thông qua thư viện `PEFT` để huấn luyện mô hình hiệu quả trên tài nguyên phần cứng hạn chế (GPU Tesla T4).
- **Tối ưu hóa**: Sử dụng `bitsandbytes` (8-bit quantization) để giảm bộ nhớ VRAM khi huấn luyện.
- **Đánh giá**: Sử dụng các chỉ số tiêu chuẩn trong dịch thuật máy như:
    - **BLEU Score**
    - **ROUGE Score**
    - **TER (Translation Error Rate)**

## 📊 Quy trình thực hiện
1. **Tiền xử lý dữ liệu**: Chuẩn hóa văn bản tiếng Trung và tiếng Việt, sử dụng `sentencepiece` để tokenization.
2. **Cấu hình mô hình**: Thiết lập cấu hình LoRA (r, alpha, dropout) phù hợp cho bài toán dịch thuật.
3. **Huấn luyện**: Tận dụng tăng tốc phần cứng với `accelerate` để tối ưu thời gian huấn luyện.
4. **Đánh giá định lượng**: Kiểm tra kết quả dựa trên tập dữ liệu Ground Truth và so sánh các chỉ số BLEU/ROUGE.

## 📝 Kết quả ví dụ
Dự án cho thấy khả năng xử lý tốt các câu phức tạp từ tiếng Trung sang tiếng Việt, giữ được ngữ nghĩa và cấu trúc câu tự nhiên.
 
## Link Kaggle: https://www.kaggle.com/code/thienan020405/nllb-600m-fine-tuning-for-zh-vi-translation

