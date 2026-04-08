# 03-canvas-template --- Vietnam Airlines Chatbot NEO

## Canvas

                Value                                      Trust   Feasibility
  ------------- ------------------------------------------ ------- -------------
  **Trả lời**   User: người cần tra cứu chuyến bay nhanh           

Pain: phải tìm giá, lịch bay thủ công\
AI: giúp query nhanh qua chat \| AI sai → user mất thời gian\
Hiện tại: không biết sai, spam\
→ cần feedback + option sửa \| Cost thấp (rule-based + API)\
Latency thấp\
Risk: hiểu sai intent, spam \|

------------------------------------------------------------------------

## Automation hay augmentation?

☑ Augmentation --- AI gợi ý, user quyết định

**Justify:**\
AI chưa đủ chính xác → cần user confirm

------------------------------------------------------------------------

## Learning signal

  \#   Câu hỏi                       Trả lời
  ---- ----------------------------- -------------------------------
  1    User correction đi vào đâu?   Log chat + intent correction
  2    Product thu signal gì?        Click CTA, retry, drop-off
  3    Data loại nào?                ☑ Domain-specific ☑ Real-time

**Marginal value:**\
Cao --- data hành vi user (search flight) là proprietary
