# Ảnh sinh bằng AI

- **Model / công cụ:**
  - **Lô 1 (9 ảnh: `g1_01`–`g1_04`, `g2_01`–`g2_04`, `g3_01`, kích thước `1536×1024`):** Sinh bằng công cụ `ImageGen` tích hợp trong Codex (lưu nhật ký trong `out/assets-batch2.json`).
  - **Lô 2 (13 ảnh bổ sung: `g1_05`–`g1_06`, `g3_02`–`g3_04`, `g4_01`–`g4_04`, `g5_01`–`g5_04`, kích thước `1264×848`):** Sinh bằng subagent `image-generator` (xuất JPEG 3:2 rồi chuyển sang PNG giữ nguyên độ phân giải gốc).
  - **Gán nhãn (`ai_images/boxes.xml`):** Kết hợp 3 ảnh gán tay ban đầu (`g1_01`–`g1_03`) của bản thân qua trình duyệt, dùng `PekingU/rtdetr_v2_r50vd` sinh nhãn nháp cho 19 ảnh còn lại rồi soi kiểm tra trực quan từng ảnh, lọc/sửa sai sót và nạp lại vào `scripts/label_ai.py` (`out/label_ai.html`) để QC.

- **Prompt (các prompt đã dùng):**
  - **G1 — Trẻ em xuất hiện cạnh/sau xe buýt đang đỗ:**
    - *Lô 1 (`g1_01`–`g1_04`):* `Use case: photorealistic-natural. Generate ONE independent landscape dashcam photograph ... Camera mounted inside a car at height 1.6m looking forward. Vietnamese residential street ..., a parked city bus on the right, one child with a backpack accompanied by a parent on the sidewalk just coming into view ...` (biến thể ánh sáng sáng/chiều/râm/bình minh, màu xe buýt và ba lô).
    - *Lô 2 (`g1_05`–`g1_06`, nhấn mạnh pha bước từ sau đuôi xe xuống lòng đường):* `Realistic dashcam photo from inside a car windshield showing car hood edge and wipers at bottom, Vietnamese urban street daytime, a white/blue (or green/white) city bus parked on the right curb seen from rear-side angle, a schoolchild with backpack stepping out into the road lane from behind the rear of the parked bus ...`
  - **G2 — Đêm mưa, người băng qua đường (`g2_01`–`g2_04`):**
    - `Use case: photorealistic-natural. Generate ONE independent landscape dashcam photograph ... Hanoi / Vietnamese urban road at night in heavy/steady/moderate visible rain. A pedestrian in a raincoat / carrying umbrellas crosses the wet road in front of the dashcam, sedan / van / city bus ahead, street lamps create wet road reflections ...`
  - **G3 — Ngõ hẹp ban ngày, nhiều người và xe đỗ:**
    - *Lô 1 (`g3_01`):* `... A narrow Vietnamese alley in bright daylight. Two pedestrians walking along opposite edges of the alley, a compact white car parked tight to the right wall and a small delivery van parked further ahead ...`
    - *Lô 2 (`g3_02`–`g3_04`):* `Realistic dashcam photo from car windshield with hood edge at bottom, narrow Vietnamese residential alley in daytime (midday sun / overcast / afternoon light), parked cars/delivery van along the sides, pedestrians walking and motorbikes passing, tube houses and overhead electric wires ...`
  - **G4 — Sương mù hoặc ngược sáng (`g4_01`–`g4_04`):**
    - *Sương mù dày (`g4_01`–`g4_02`):* `Realistic dashcam photo from car windshield with hood edge at bottom, Vietnamese suburban two-lane road / rural highway in dense morning fog, low visibility, a passenger bus and cars ahead with glowing taillights/headlights, pedestrian/cyclist on the roadside shoulder ...`
    - *Ngược sáng mạnh (`g4_03`–`g4_04`):* `Realistic dashcam photo from car windshield with hood edge at bottom, Vietnamese city street at late afternoon / early morning facing directly into strong low-angle blinding sun glare and lens flare, backlit silhouettes of a bus, cars ahead, and pedestrian crossing/waiting ...`
  - **G5 — Giờ tan tầm đông đúc (`g5_01`–`g5_04`):**
    - `Realistic dashcam photo from car windshield with hood edge at bottom, crowded Vietnamese city street during evening/morning rush hour (Hanoi intersection, HCMC boulevard, school gate, bridge approach), heavy mixed traffic with buses, cars, commuters on motorbikes, and pedestrians crossing/waiting ...`

- **Số ảnh sinh ra:** **23 ảnh** (9 ảnh từ lô 1 + 14 ảnh sinh thực tế ở lô 2). **Số ảnh giữ lại:** **22 ảnh** (`G1`: 6 ảnh, `G2`: 4 ảnh, `G3`: 4 ảnh, `G4`: 4 ảnh, `G5`: 4 ảnh; đã loại 1 bản nháp `g1_05` do trùng biển số `29B-123.45` với `g1_06` và sinh lại bản biển `29B-316.84`).

- **Lỗi thường gặp ở ảnh AI:**
  1. *Lỗi chữ nhỏ (Text hallucination):* Biển hiệu cửa hàng ở rìa ảnh (`g1_05`), chữ LED tuyến xe buýt (`g5_02`) hoặc một số biển số xe ở xa bị nhòe, sai chính tả hoặc ghép ký tự lạ.
  2. *Bất hợp lý về ngữ cảnh giao thông:* Xe buýt đỗ ngược chiều lên nửa vỉa hè gạch (`g1_02`), xe khách đỗ/chạy ngược chiều ở làn phải (`g4_04`), luồng di chuyển ở ngã tư đông hơi hỗn loạn (`g5_01`), hoặc xe ô tô đỗ ép quá sát tường (`g3_01`).
  3. *Chữ/chỉ số OSD giả trên khung hình:* Một số ảnh tự sinh dòng ngày giờ/tốc độ dashcam ở góc (`g3_04`, `g4_01`–`g4_03`), như `g4_01` hiện `88 km/h` dù bối cảnh đường vắng trông khá tĩnh; góc dưới phải `g2_01` có vệt chữ mờ trên kính lái.
  4. *Chi tiết nhỏ và biên vật thể mờ:* Bàn chân người đi bộ dưới mưa ban đêm (`g2_01`, `g2_04`) hoặc người đi xe máy ở xa trong cảnh đông (`g5_01`, `g5_04`) còn hơi nhòe nét.
  5. *Khác biệt độ phân giải giữa 2 đợt sinh:* Lô 1 có kích thước `1536×1024`, lô 2 là `1264×848` (cùng tỷ lệ ~3:2 ngang).

- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Hơn ảnh CARLA:**
    - *Bối cảnh Việt Nam chân thực:* Phản ánh đúng đặc trưng đường phố Việt Nam (ngõ nhỏ nhà ống, dây điện, cờ, biển hiệu tiếng Việt, xe buýt nội đô, áo mưa, nón lá, mật độ xe máy dày đặc), trong khi CARLA Town03 dùng kiến trúc phương Tây và lặp lại cùng một số góc phố.
    - *Thể hiện thời tiết & ánh sáng rõ rệt hơn:* Ảnh AI ở `G2` và `G4` tái hiện rõ hạt mưa, giọt nước trên kính lái, ánh đèn phản xạ trên mặt đường ướt, sương mù dày làm mờ dần theo chiều sâu và lóa nắng ngược sáng — khắc phục hạn chế của lô CARLA (mưa 42 và sương 12 gần như không thấy rõ, nhiều cảnh rơi vào hầm hoặc gầm cầu).
    - *Không lỗi vật lý thô và đỡ lặp bố cục:* Không có lỗi bánh xe lơ lửng khỏi mặt đường, xe đâm xuyên cây/cột hoặc dí sát tường như nhiều frame trong CARLA; mật độ giao thông giờ cao điểm (`G5`) phong phú hơn hẳn cảnh 1 xe buýt + 1 người lặp lại ở CARLA.
  - **Kém ảnh CARLA:**
    - *Không có nhãn ground-truth tự động từ engine:* CARLA sinh sẵn bounding box 2D, semantic/instance segmentation mask chính xác từng pixel và giá trị `visibility` ngay cả trong vùng tối hoặc bị che khuất; ảnh AI phải gán nhãn thủ công hoặc qua detector nháp rồi kiểm duyệt bằng mắt (`ai_images/boxes.xml` gồm 219 box: 126 `person`, 74 `car`, 19 `bus`), dễ bỏ sót hoặc lệch biên ở các đối tượng nhỏ/xa và không có mask phân vùng pixel.
    - *Khó kiểm soát chính xác hình học và kịch bản theo tham số:* CARLA cho phép cố định seed, góc camera (`FOV`, `pitch`) và đặt đúng vị trí bị che khuất; ảnh AI hay hiểu sai pha *occlusion* (4 ảnh đầu `G1` trẻ em vẫn đi trên vỉa hè cạnh/trước xe buýt thay vì ló ra từ sau đuôi xe) và đôi lúc tạo chi tiết sai logic giao thông (xe ngược chiều, biển chữ méo, OSD ảo).
    - *Thiếu chuỗi frame liên tiếp (Temporal sequence):* Ảnh AI được sinh độc lập từng khung hình nên không tạo được chuỗi thời gian liền mạch (ví dụ người bước dần từ sau xe ra giữa đường) như mô phỏng CARLA.
