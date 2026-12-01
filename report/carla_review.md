# Report review lô ảnh CARLA

Kịch bản đối chiếu: [S-01](../SCENARIO.md). Mỗi mục được nhận xét từ ảnh gốc và [ảnh nhãn mô phỏng](../labels_carla/README.md) tương ứng.

Trong bài này, “khung” là box chữ nhật quanh vật, “phần tô màu” là mask. Nhận xét dựa trên việc xem ảnh, không phải kiểm định từng pixel. Xe buýt nằm ngang là chủ ý của đề; xe xuyên cây, đè vỉa hè hoặc trông lơ lửng là vấn đề riêng của cảnh. Các đề xuất dưới đây chưa được thực hiện lại trên CARLA.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- **Hiện trạng:** Xe buýt nằm ngang đường, người đi bộ ở trước thân xe, phía sau có tòa nhà đỏ. Cách đặt xe ngang khớp S-01, xe nằm ngang không đúng với hướng mặt đường, bánh xe trông như nhấc khỏi mặt đường nên cảnh chưa tự nhiên. Trời tối và đường có phản sáng, chưa thấy rõ mưa.

- **Nhận xét nhãn:** Ảnh nhãn có một khung người và một khung xe buýt. Khung người bao được đầu và chân; phần tô màu tách người khỏi thân xe. Màu xe bám theo thân và bánh, chưa thấy lệch lớn ở mức nhìn tổng thể. Giữ hai nhãn này.

- **Cần cải thiện kịch bản:** Hạ xe xuống cho bánh chạm mặt đường và kiểm tra bóng xe. Giữ xe chắn ngang như đề; thử tăng mưa từ 42 lên 60 để dấu hiệu mưa rõ hơn.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- **Hiện trạng:** Đuôi xe buýt đè lên dải phân cách giữa đường, thân cây đâm xuyên thẳng qua đuôi xe và cửa kính. Người đi bộ ở trước đầu xe bên phải. Xe ngang đường là đúng ý đề, nhưng đè lên dải phân cách và xuyên cây là lỗi va chạm vật thể rõ rệt. Mặt đường sáng phản chiếu, chưa thấy rõ mưa.

- **Nhận xét nhãn:** Khung người ôm khá sát từ đầu đến chân, màu người tách khỏi xe. Khung xe bao được cả thân, bánh và gương; vùng cây chồng với cửa kính khó phân biệt hoàn toàn trên ảnh tô màu. Không kết luận mask sai chỉ vì cảnh có xe xuyên cây. Giữ nhãn người và xe để review, nhưng đánh dấu ảnh có lỗi đặt vật thể.

- **Cần cải thiện kịch bản:** Dời xe ra khỏi gốc cây và dải phân cách, cho các bánh nằm trên mặt đường. Sửa vị trí xe trước rồi mới chỉnh chỗ người đi qua; vẫn giữ xe chắn tầm nhìn như S-01.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- **Hiện trạng:** Xe buýt chắn ngang đoạn đường rộng, người ở trước giữa thân xe, hai bên có cột đèn. Trời tối nhưng người còn nhìn rõ; mưa chưa nổi bật. Bánh xe và bóng trên đường chưa tạo cảm giác xe đứng chắc trên mặt đất.

- **Nhận xét nhãn:** Có nhãn riêng cho người và xe buýt. Khung người theo được dáng đang bước; màu người không bị gộp vào xe. Khung xe bao cả gương, màu bám theo thân và hai bánh nhìn thấy. Giữ các nhãn chính.

- **Cần cải thiện kịch bản:** Chỉnh độ cao xe cho bánh chạm đường, thêm ánh sáng và bóng sát chân bánh. Thêm một xe con nhìn rõ ở xa thay vì để đoạn đường quá trống.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- **Hiện trạng:** Cây ở bên trái che phần đuôi xe buýt, đuôi xe nằm lấn lên dải phân cách. Người đứng ngay mép dải phân cách trước bánh xe bên trái ảnh; có xe đỏ trên đường phía phải. Đúng cảnh người đi trước xe ngang, nhưng vị trí xe sát cây và dải phân cách còn thiếu hợp lý.

- **Nhận xét nhãn:** Người, xe buýt và xe đỏ đều có nhãn riêng. Màu xe buýt chừa ra vùng cây che ở mép trái, màu người tách khỏi bánh xe. Xe đỏ có khung và phần tô màu theo thân xe, không lấy vùng đèn phản xuống đường. Giữ ba nhãn nhìn rõ này.

- **Cần cải thiện kịch bản:** Dời đuôi xe buýt khỏi cây và dải phân cách, chừa khoảng trống giữa xe và gốc cây. Giữ xe đỏ làm cảnh có thêm phương tiện, nhưng bố trí lối đi cho người rõ ràng hơn.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- **Hiện trạng:** Xe buýt ở rất gần, chiếm gần hết chiều ngang ảnh, bánh xe trông như lơ lửng. Người trước thân xe còn thấy rõ; phía phải là vỉa hè có chậu cây và một khối đỏ giống xe/ki-ốt ở phía xa sau đầu xe buýt. Cảnh đúng ý người đi trước xe nhưng còn lỗi đặt xe và chưa thể hiện rõ mưa.

- **Nhận xét nhãn:** Khung người và xe buýt bao được phần chính của từng vật, màu người tách khỏi xe. Dưới gầm còn một nhãn car rất mỏng, box 77×5 px, chỉ khoảng 1,2% diện tích xe đó còn nhìn thấy theo dữ liệu nhãn. Khối đỏ phía xa góc phải không có nhãn trong dữ liệu (cần xác minh lại xem là vật trang trí tĩnh của bản đồ hay sót nhãn xe). Nên lọc nhãn car dưới gầm vì gần như không nhận ra được xe; giữ người và xe buýt.

- **Cần cải thiện kịch bản:** Hạ xe xuống đúng mặt đường, tránh đầu xe đè vào vỉa hè hoặc chậu cây. Lùi camera ra một chút để thấy trọn xe và khoảng đường xung quanh.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- **Hiện trạng:** Xe buýt nằm ngang ở đoạn đường cong, người đi bộ ở trước phần đầu xe bên phải. Phía sau có nhà mái đỏ và hàng rào. Cảnh khá vắng, chủ yếu thấy xe buýt và người; đường có phản sáng nhưng mưa chưa rõ.

- **Nhận xét nhãn:** Ảnh nhãn tách được người và xe buýt. Khung người đủ đầu và chân; màu xe theo thân và bánh, không tô lên hàng rào phía sau. Chưa thấy vật lớn nhìn rõ nào khác bị bỏ sót. Giữ hai nhãn chính.

- **Cần cải thiện kịch bản:** Kiểm tra bánh xe tiếp xúc đúng mặt đường cong, không đặt xe chênh khỏi đường. Thêm một vài xe ở xa và cho người đi qua ở vài thời điểm khác nhau.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- **Hiện trạng:** Xe buýt nằm ngang gần tòa nhà đỏ, đuôi xe sát dải phân cách bên trái. Có xe con ở làn bên kia dải phân cách tại mép trái ảnh và người đi trước thân xe. Một xe con khác nằm ngay phía sau xe buýt, chỉ ló phần đầu/gầm sáng dưới thân buýt, tạo cảm giác hai xe chồng khít lên nhau.

- **Nhận xét nhãn:** Người, xe buýt và xe con ở mép trái đều có nhãn; xe con được bao theo phần còn nằm trong ảnh. Dưới gầm có thêm nhãn car 82×18 px, chỉ khoảng 18,3% còn nhìn thấy. Giữ xe con bên trái, người và xe buýt; nhãn xe bị che dưới gầm nên để nhóm khó riêng hoặc lọc khỏi bộ cơ bản.

- **Cần cải thiện kịch bản:** Dời đuôi xe khỏi dải phân cách và tách xe con phía sau ra để không chồng thân vào xe buýt. Nếu muốn tạo ca bị che, đặt xe con phía sau xe buýt nhưng vẫn để lộ phần dễ nhận ra.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- **Hiện trạng:** Xe buýt nằm ngang trong hầm, phần đuôi sát cột bên trái, đầu xe sát tường bên phải. Người ở trước bánh trái ảnh; bánh xe trông chưa chạm đường tự nhiên. Cảnh có mái che nên không thể hiện rõ tình huống đêm mưa ngoài đường.

- **Nhận xét nhãn:** Khung người bao được cả dáng đứng; màu người tách khỏi xe. Màu xe chừa vùng cột bên trái. Có một nhãn car dưới gầm chỉ 38×9 px, mức nhìn thấy khoảng 3,1%, không đủ rõ để nhận ra xe từ ảnh gốc. Nên lọc nhãn xe con rất nhỏ này, giữ người và xe buýt.

- **Cần cải thiện kịch bản:** Dời xe ra khỏi cột và tường, chỉnh bánh chạm đường. Giữ một số ảnh trong hầm làm ca riêng, bổ sung ảnh ngoài trời để có mưa và đường ướt rõ hơn.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- **Hiện trạng:** Xe buýt nằm ngang trước tòa nhà trắng, người đi bộ trước nửa phải thân xe. Đầu xe gần vỉa hè bên phải; bánh xe trông như nhấc khỏi đường. Người vẫn nhìn rõ, nhưng cách đặt xe chưa thật và mưa còn khó thấy.

- **Nhận xét nhãn:** Khung người ôm được phần nhìn thấy, màu người không bị nhập vào màu xe. Phần tô xe bám quanh thân và hai bánh; nhà phía sau không bị tô thành xe. Giữ hai nhãn, lỗi bánh xe lơ lửng cần ghi ở phần cảnh.

- **Cần cải thiện kịch bản:** Chỉnh xe xuống mặt đường và chừa khoảng cách với vỉa hè, tòa nhà. Thay vị trí người để không lặp mãi một người trước giữa thân xe.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- **Hiện trạng:** Xe buýt chắn ngang khúc đường cong, đầu xe nằm trên phần mép đường phía phải và trông nhấc cao. Người đi trước bánh xe bên trái ảnh. Nền có cỏ và tường, đường khá trống; mưa chưa rõ.

- **Nhận xét nhãn:** Người và xe buýt có hai nhãn tách riêng. Màu người bám theo dáng, không lấy bánh xe phía sau; màu xe không phủ cả bãi cỏ. Hai vật đủ lớn để giữ, chưa thấy lệch lớn ở khung chính.

- **Cần cải thiện kịch bản:** Đặt lại xe để cả hai bánh nhìn thấy cùng nằm trên mặt đường, không kê lên bãi cỏ hoặc mép đường. Sau đó cho người đi qua phía trước đầu xe để tình huống dễ hiểu hơn.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- **Hiện trạng:** Xe buýt nằm ngang trước tường gạch và cây, người đi trước thân xe hơi lệch phải. Bánh xe trông cao hơn mặt đường, cảnh vắng. Có ánh đèn và mặt đường phản sáng nhưng chưa thấy mưa nổi bật.

- **Nhận xét nhãn:** Khung người đủ đầu và chân, phần tô người tách rõ khỏi thân xe. Khung xe bao cả gương; mask theo thân và bánh, không tô cây phía sau. Giữ hai nhãn chính.

- **Cần cải thiện kịch bản:** Hạ xe cho bánh chạm đường. Đổi người, quần áo và bước đi ở một số ảnh, thay vì lặp một người và một cách đứng trong cả lô.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- **Hiện trạng:** Xe buýt ở gần camera, người đi trước bánh xe bên trái ảnh, phía sau là dãy nhà cao tầng. Người và bánh xe sau chồng lên nhau khi nhìn từ camera. Bánh sau trông hơi hở khỏi mặt đường trong khi bánh trước chạm/hơi lún nhẹ xuống nền nhựa, chưa tạo cảm giác xe đỗ tự nhiên.

- **Nhận xét nhãn:** Khung người bao được dáng đang bước, phần tô người tách khỏi bánh xe dù hai vật chồng lên nhau. Xe buýt có khung riêng và vùng tô theo thân xe. Giữ nhãn người và xe; không coi việc hai khung giao nhau là lỗi nếu mask vẫn tách đúng.

- **Cần cải thiện kịch bản:** Chỉnh độ cao xe rồi lùi camera để thấy rõ vị trí bánh so với đường. Đặt người ra trước đầu xe ở một số ảnh để bớt lặp cảnh người chồng lên bánh.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- **Hiện trạng:** Đầu xe buýt dí sát tường đá bên phải khiến đèn pha của chính xe buýt hắt mảng sáng cháy rất gắt lên tường; người đi trước nửa phải thân xe và bánh xe trông như nhấc khỏi đường. Có xe khác ló ít ở làn bên trái và dưới gầm đuôi xe, nhưng chưa thấy rõ cảnh mưa.

- **Nhận xét nhãn:** Người và xe buýt được tách riêng, khung chính bao đúng vùng vật nhìn thấy. Có car 80×6 px dưới gầm, mức nhìn thấy khoảng 2,8%: nên lọc. Car ở mép trái chỉ 23×29 px và khoảng 26,5% nhìn thấy, còn nhận ra một phần nên giữ làm ca bị che hoặc tách nhóm khó.

- **Cần cải thiện kịch bản:** Sửa độ cao xe và dời xe buýt ra khỏi tường đá để không bị đèn pha rọi chói thẳng vào tường; đặt xe con lệch ra để lộ nhiều thân hơn thay vì chỉ thấy một vệt dưới gầm.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- **Hiện trạng:** Người đi bộ ở trước giữa xe buýt, bên phải có xe đỏ nằm sát mép ảnh. Xe buýt nằm ngang, phía đuôi gần vỉa hè; các bánh trông không đứng chắc trên đường. Đèn tạo nhiều vùng sáng nhưng mưa chưa rõ.

- **Nhận xét nhãn:** Cả người, xe buýt và xe đỏ đều có nhãn. Xe đỏ bị cắt ở mép phải, khung nhãn bao phần xe còn trong ảnh và không lấy vệt đèn trên đường. Màu người tách khỏi thân xe; giữ ba nhãn này.

- **Cần cải thiện kịch bản:** Hạ xe buýt xuống mặt đường và dời đuôi khỏi vỉa hè nếu bị lấn. Đưa xe đỏ vào sâu hơn trong khung hình để có thêm ảnh xe con trọn vẹn.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- **Hiện trạng:** Xe buýt chắn ngang sát tường đá; bánh phía đuôi nằm ngay mép dải phân cách bên trái, đầu xe gần tường. Người đứng trước đầu xe bên phải. Đúng ý xe chắn tầm nhìn, nhưng cách xe gác lên mép dải phân cách nhìn không tự nhiên.

- **Nhận xét nhãn:** Người có khung riêng bao được cả đầu và chân, màu người không bị nhập vào bánh xe. Màu xe bám theo thân, gương và bánh; phần dải phân cách ngoài xe không bị tô cả mảng. Giữ hai nhãn.

- **Cần cải thiện kịch bản:** Dời xe ra khỏi dải phân cách và tường, chỉnh các bánh về cùng mặt đường. Chụp thêm lúc người còn sau đầu xe rồi vừa bước ra để có nhiều mức bị che.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- **Hiện trạng:** Có một người đi trước đầu xe và một người áo xanh đứng trên vỉa hè bên phải. Xe buýt ngang đường, nằm rất sát hai bên vỉa hè và trông hơi nhấc khỏi đường. Ảnh có thêm người bên đường, nhưng mưa vẫn chưa rõ.

- **Nhận xét nhãn:** Hai người đều có khung và màu nhãn riêng, không bị gộp thành một người. Người áo xanh có đủ đầu, thân và chân trong khung; người gần bánh xe được tách khỏi xe buýt. Giữ cả hai người và xe buýt.

- **Cần cải thiện kịch bản:** Đặt xe vừa lòng đường, không đè lên vỉa hè và chỉnh bánh chạm đất. Giữ thêm người bên đường, đồng thời thay quần áo và khoảng cách người để ảnh đa dạng hơn.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- **Hiện trạng:** Người đi trước bánh xe bên trái ảnh, xe buýt nằm ngang giữa đường, phía sau có tường và cây. Đầu xe trông cao hơn mặt đường. Cảnh vẫn chủ yếu một người và một xe nên khá giống các ảnh trước.

- **Nhận xét nhãn:** Khung người bao được dáng bước; màu người tách khỏi bánh xe và thân xe. Màu xe bám theo thân và bánh, chưa thấy vật lớn nhìn rõ khác bị bỏ sót. Giữ hai nhãn chính.

- **Cần cải thiện kịch bản:** Chỉnh bánh xe xuống đúng mặt đường. Thay khoảng cách người với xe và lấy cả lúc người bị xe che một phần, thay vì luôn thấy gần hết người.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- **Hiện trạng:** Xe buýt rất gần camera, đuôi xe lấn sang vỉa hè bên trái. Người đi trước thân xe, trên đường có mũi tên và vạch trắng. Một số bánh trông như không chạm đất; mưa khó nhận ra.

- **Nhận xét nhãn:** Người và xe buýt có nhãn riêng; màu người tách khỏi xe và bao được chân. Phần tô xe theo thân và bánh, không tô hết vỉa hè. Giữ các nhãn chính nhưng ghi riêng lỗi xe lấn vỉa hè ở phần hiện trạng.

- **Cần cải thiện kịch bản:** Dời xe khỏi vỉa hè, đặt bánh đúng độ cao mặt đường. Lùi camera một chút để thấy rõ chỗ xe chiếm đường và thêm thời điểm người vừa ló ra khỏi xe.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- **Hiện trạng:** Xe buýt nằm ngang ngã giao, người đứng trước thân xe với dáng nhìn nghiêng. Có đèn giao thông đỏ và nhà phía xa, nhưng đường trong ảnh rất vắng. Bánh xe trông lơ lửng, chưa giống tình huống giao thông thật.

- **Nhận xét nhãn:** Khung người hẹp theo dáng nhìn nghiêng, vẫn bao được phần người nhìn thấy, không nên nới chỉ vì các ảnh khác có người rộng hơn. Màu người tách khỏi xe; xe buýt có khung riêng và màu theo thân, bánh. Giữ hai nhãn.

- **Cần cải thiện kịch bản:** Hạ xe xuống mặt đường. Bổ sung xe ở các nhánh giao lộ và người chờ bên đường, nhưng vẫn chừa chỗ để thấy rõ người đang băng qua.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- **Hiện trạng:** Xe buýt nằm ngang dưới cầu, người đi trước gần bánh xe bên phải ảnh. Đầu xe sát cột tròn và vỉa hè, các bánh trông nhấc khỏi đường. Cảnh có mái che nên chưa cho thấy rõ đêm mưa như S-01.

- **Nhận xét nhãn:** Người và xe buýt có khung riêng, màu người không bị gộp vào bánh xe. Cột cạnh đầu xe không bị tô cả thành xe. Hai nhãn chính đủ lớn để giữ.

- **Cần cải thiện kịch bản:** Đặt xe xuống đúng mặt đường và dời ra khỏi cột cầu. Thêm cảnh bên ngoài gầm cầu để thể hiện rõ mưa; giữ cảnh này làm trường hợp dưới cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- **Hiện trạng:** Xe con bên trái đang bật đèn, xe buýt chắn ngang phía trước, người đi gần bánh xe bên trái ảnh. Xe con và đuôi xe buýt chồng lên nhau trong hình; bánh buýt có cảm giác cao khỏi đường.

- **Nhận xét nhãn:** Xe con bên trái có nhãn bao phần nhìn thấy, khoảng 58% theo dữ liệu; nên giữ làm ca bị che. Người được tách khỏi xe buýt. Còn một nhãn car dưới gầm chỉ 6×2 px, khoảng 0,1% nhìn thấy: nên lọc vì chỉ là vài pixel.

- **Cần cải thiện kịch bản:** Chỉnh bánh xe buýt chạm đường, bố trí xe con phía sau có khoảng cách rõ ràng, tránh hai thân xe xuyên nhau. Tạo thêm ảnh xe con lộ nhiều hơn để dễ đối chiếu.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- **Hiện trạng:** Cột lớn bên trái che phần đuôi xe buýt trong hầm, người đi trước đầu xe. Đầu xe gần tường sáng bên phải, bánh xe trông chưa đặt đúng trên đường. Cảnh bị mái che nên mưa ngoài trời không rõ.

- **Nhận xét nhãn:** Mask xe chừa ra phần cột chắn ở bên trái, khung vẫn bao cả phần xe còn nhìn thấy ở hai phía. Xe còn khoảng 86,2% nhìn thấy theo dữ liệu nhãn, đủ để giữ làm ca bị che. Người có khung riêng, thấy được đầu và chân.

- **Cần cải thiện kịch bản:** Dời xe để thân xe không xuyên cột và đầu xe không sát tường quá. Chỉnh bánh chạm mặt đường, thêm vài ảnh ở ngoài hầm cho đúng cảnh đêm mưa.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- **Hiện trạng:** Xe buýt nằm ngang dưới cầu, người đi trước giữa thân xe. Đầu xe ở trên phần vỉa hè bên phải, bánh xe trông nhấc khỏi đường; phía sau có cửa cuốn. Cảnh còn lỗi đặt xe dù đúng hướng xe chắn ngang.

- **Nhận xét nhãn:** Khung người bao được dáng đang đi, màu người tách khỏi thân xe. Màu xe theo thân và hai bánh, nhà và cửa cuốn không bị tô thành xe. Giữ nhãn người và xe; lỗi đặt xe thuộc phần cảnh.

- **Cần cải thiện kịch bản:** Dời đầu xe ra khỏi vỉa hè, hạ xe xuống mặt đường. Chừa khoảng trống với nhà và thêm cảnh ngoài trời, tránh dùng quá nhiều ảnh dưới cầu cho bài đêm mưa.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- **Hiện trạng:** Cột lớn giữa ảnh che nhiều thân xe buýt. Người đứng trước chân cột nằm trong bóng tối, vẫn có thể thấy dáng người nhưng rất khó nhìn. Đầu xe bên phải trông nhấc lên; đây là cảnh khó do vừa tối vừa có vật chắn.

- **Nhận xét nhãn:** Mask xe được chia thành phần nhìn thấy ở hai bên cột và không phủ cả cột. Box xe vẫn bao qua cột là chấp nhận được vì box là hình chữ nhật; mask mới cần chừa chỗ cột. Xe còn khoảng 66% nhìn thấy. Người tối nhưng có nhãn riêng; giữ làm ca khó, không gọi là mất nhãn chỉ vì ảnh tối.

- **Cần cải thiện kịch bản:** Kiểm tra và sửa chỗ xe sát cột, chỉnh bánh xe về mặt đường. Thêm đèn nhẹ ở chỗ người, chụp thêm lúc người bước ra khỏi bóng cột để có ảnh dễ và khó của cùng tình huống.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- **Hiện trạng:** Xe buýt nằm ngang vạch qua đường, người trước đầu xe khá tối. Có xe đỏ ló phía phải và ánh đèn phản trên mặt đường. Bánh xe buýt trông lơ lửng; dấu hiệu mưa chưa rõ dù cảnh tối và đường có phản sáng.

- **Nhận xét nhãn:** Người tối nhưng vẫn có khung và màu nhãn riêng, nên giữ làm ca khó. Xe đỏ phía phải có box 57×36 px, còn khoảng 45,7% nhìn thấy, giữ làm ca bị che. Một nhãn car khác chỉ 3×3 px dưới gầm nên lọc; không coi vài pixel đó là xe nhìn rõ.

- **Cần cải thiện kịch bản:** Hạ xe buýt xuống đúng mặt đường, thêm ánh sáng vừa đủ để nhận ra người mà vẫn giữ trời tối. Bố trí xe đỏ lộ rõ hơn và tăng dấu hiệu mưa.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- **Hiện trạng:** Xe buýt nằm ngang trên đoạn đường lộ thiên có cầu vượt ở phía xa bên trái (không nằm dưới gầm cầu), người đi trước giữa thân xe; phía sau bên phải có nhà. Bánh sau trông nhấc hẳn khỏi mặt đường, đầu xe sát vỉa hè phải; trời tối nhưng chưa thấy rõ mưa.

- **Nhận xét nhãn:** Người và xe buýt có khung, màu nhãn tách riêng. Ngoài ra có nhãn car phía xa chỉ 9×4 px: dù dữ liệu ghi không bị che, xe vẫn quá nhỏ để nhận ra rõ. Nên lọc nhãn nhỏ này; giữ người và xe buýt.

- **Cần cải thiện kịch bản:** Chỉnh xe xuống mặt đường và tránh lấn vỉa hè. Đưa xe con xa lại gần hơn nếu muốn dùng nhãn xe đó, đổi vị trí người để bớt lặp ảnh.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- **Hiện trạng:** Vật cản lớn bên trái che đuôi xe buýt; người gần chỗ bị che nằm trong vùng rất tối. Tường bên phải có mảng sáng mạnh, bánh trước xe trông cao khỏi đường. Khó nhìn rõ người dù xe còn thấy khá nhiều.

- **Nhận xét nhãn:** Mask xe chừa vùng vật cản bên trái, xe còn khoảng 79,7% nhìn thấy theo dữ liệu nhãn. Người có box và màu riêng dù rất tối; không phải bị bỏ nhãn. Giữ người và xe làm ca khó, nhưng chưa dùng độ tối làm bằng chứng người bị che hoàn toàn.

- **Cần cải thiện kịch bản:** Kiểm tra chỗ xe sát vật cản để tránh xuyên nhau, chỉnh độ cao bánh xe. Giảm chênh lệch ánh sáng: thêm đèn nhẹ vào người và bớt đèn hắt lên tường.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- **Hiện trạng:** Có người trước đầu xe bên phải và người khác đứng xa hơn trên vỉa hè sát mép phải ảnh. Xe buýt chắn ngang, đuôi xe lấn vỉa hè bên trái và bánh trông nhấc khỏi đường. Ảnh có thêm người xa nhưng vẫn chưa rõ mưa.

- **Nhận xét nhãn:** Cả hai người đều có nhãn riêng. Người xa có box 40×92 px, còn đủ lớn để giữ, không nên bỏ chỉ vì đứng sát mép ảnh. Màu người gần tách khỏi đầu xe; xe buýt có khung và mask riêng.

- **Cần cải thiện kịch bản:** Dời đuôi xe ra khỏi vỉa hè và chỉnh bánh chạm đường. Giữ thêm người ở xa, nhưng đưa người đó vào trong khung hình hơn để có nhiều ảnh trọn người.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- **Hiện trạng:** Người đi trước bánh xe bên trái ảnh, xe buýt nằm ngang gần cột đèn ở giao lộ. Phía sau có nhiều khoảng trống, đường khá vắng. Bánh xe và bóng chưa tạo cảm giác xe đứng chắc trên đường.

- **Nhận xét nhãn:** Khung người bao được dáng đứng trước bánh; phần tô người không gộp với màu xe. Khung xe bao cả gương sát cột đèn, mask không phủ cả cột đèn. Giữ nhãn người và xe buýt.

- **Cần cải thiện kịch bản:** Chỉnh bánh xe xuống mặt đường, chừa khoảng cách với cột đèn và vỉa hè. Đổi vị trí người và thêm xe ở xa để cảnh giao lộ bớt trống.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- **Hiện trạng:** Đầu xe buýt dí sát tường đá bên phải khiến đèn pha hắt mảng sáng rất gắt lên tường, người trước nửa phải thân xe; đuôi xe sát dải phân cách bên trái. Cảnh lặp lại đoạn đường của ảnh 13 và 15, chưa cho thấy mưa rõ.

- **Nhận xét nhãn:** Người và xe buýt có nhãn riêng, màu người tách khỏi bánh xe. Dưới đuôi xe có nhãn car 81×11 px, chỉ khoảng 9,4% nhìn thấy, khó nhận ra xe từ ảnh gốc. Nên lọc nhãn xe con dạng vệt mỏng này; giữ người và xe buýt.

- **Cần cải thiện kịch bản:** Đặt xe tránh dải phân cách và dời khỏi tường đá để không bị chói đèn pha, kiểm tra bánh chạm đường. Dời xe con ra để lộ rõ hơn thay vì chỉ thấy dưới gầm; thay vị trí chụp và làm mưa rõ hơn để giảm cảnh lặp.

## Tổng kết cả lô

### 3 vấn đề lặp lại nhiều nhất

1. **Vị trí và độ cao xe chưa tự nhiên.** Nhiều ảnh có bánh xe trông nhấc khỏi đường (do sai độ cao Z/góc nghiêng theo mặt đường và thiếu bóng tiếp xúc), chẳng hạn 01, 05, 10, 19, 23, 25 và 26. Ảnh 02 có cây đâm xuyên thân xe; nhiều ảnh có phần xe đè lên dải phân cách hoặc vỉa hè (02, 04, 15, 18, 23, 28) hay đầu xe dí sát tường làm đèn pha rọi cháy sáng (13, 30). Xe ngang đường đúng đề, nhưng không có nghĩa xe được xuyên cây, kê lên vỉa hè hoặc dí sát tường.
2. **Chưa thấy rõ đêm mưa và sương theo S-01.** Yêu cầu S-01 đặt mặt trời −8°, mưa 42, mây 66, sương 12; thực tế trời tối và đường phản sáng khá rõ, nhưng cả mưa lẫn sương đều chưa nổi bật khi xem ảnh. Một số ảnh lại nằm trong hầm (08, 22, 24) hoặc dưới cầu (20, 23) nên càng che mất điều kiện thời tiết. Không thể khẳng định cấu hình mưa sai chỉ từ ảnh, nhưng hình ảnh chưa thể hiện tốt yêu cầu này.
3. **Mật độ và tình huống người – xe chưa đạt S-01.** S-01 đặt mục tiêu tối đa 40 xe, 20 người và yêu cầu có *người khuất sau xe buýt* ở một số frame; nhưng trong cả 30 ảnh, người đi bộ chính (`person #3`) đều đứng phía trước xe với `visibility` 0,999–1,0 (gần như lộ toàn thân). Đa số cảnh chỉ thấy 1 xe buýt và 1 người (nhiều frame chỉ có 3–8 đối tượng trong `objects.json` quanh camera như 03, 09, 10, 11, 16, 17, 19, 21, 23, 24, 26), thưa hơn nhiều so với kỳ vọng.

### Nhãn nên giữ và nhãn nên lọc

- Giữ các nhãn người và xe buýt chính vì đều còn thấy được vật; phần tô màu nhìn tổng thể tách được người khỏi xe. Giữ các xe con còn nhận ra rõ, kể cả bị cắt mép hoặc bị che một phần ở ảnh 04, 07, 14, 21 và 25. Giữ người đứng xa ở ảnh 28. Riêng khối đỏ góc phải ảnh 05 chưa có nhãn cần kiểm tra lại xem là vật trang trí bản đồ hay bị sót nhãn xe.
- Các nhãn car chỉ còn vệt mỏng hoặc vài pixel nên lọc khỏi bộ cơ bản: ảnh 05 (77×5 px), 08 (38×9 px), 13 (80×6 px), 21 (6×2 px), 25 (3×3 px), 26 (9×4 px), 30 (81×11 px). Đây là đề xuất lọc nhãn nhỏ, không có nghĩa đã xóa hay sửa file nhãn.
- Xe con dưới gầm ở ảnh 07 (82×18 px, khoảng 18,3% nhìn thấy) và xe con nhỏ ở mép trái ảnh 13 (23×29 px, khoảng 26,5% nhìn thấy) nên tách nhóm khó hoặc xem lại trước khi đưa vào bộ cơ bản. Người tối trong ảnh 24 và 27 vẫn có nhãn; nên giữ làm ca thiếu sáng, không gọi là bị bỏ sót.
- Box xe có thể bao qua cả cột ở giữa như ảnh 24 vì box là hình chữ nhật. Điều cần kiểm tra là mask có chừa phần cột hay không. Không coi khung lớn hoặc hai khung giao nhau tự nó là lỗi nhãn.

### Tình huống còn thiếu

- Người còn khuất sau đầu xe, vừa ló đầu hoặc nửa người ra, rồi mới bước hẳn ra đường; phần lớn ảnh hiện tại đã thấy gần hết người chính.
- Nhiều kiểu người hơn: trẻ em, người lớn tuổi, quần áo sáng/tối và các tư thế đi khác nhau.
- Mưa nhìn rõ ngoài trời, có mức mưa nhẹ và mưa nặng; thêm cảnh đường tối nhưng vẫn nhận ra được người.
- Nhiều xe con và xe buýt ở khoảng cách khác nhau, giao lộ có xe chạy qua, tránh lặp quá nhiều cảnh một người và một xe.

### Đề xuất kịch bản cho lần chạy sau

- Giữ Town03 và seed 1729 cho lượt sửa đầu để dễ so với bộ hiện tại. Ưu tiên đặt lại xe: căn lại độ cao Z và góc nghiêng theo mặt đường để bánh chạm đất, thân xe không xuyên cây, cột hoặc tường, không đè dải phân cách/vỉa hè và không dí sát tường gây chói đèn pha. Kiểm tra cả bóng tiếp xúc và khoảng hở dưới bánh trước khi xuất ảnh.
- Vẫn cho xe buýt gần ngang đường như S-01, nhưng chỉ chọn vị trí lòng đường đủ rộng. Sau khi sửa chỗ xe, lấy các frame người còn sau đầu xe, vừa ló ra, rồi xuất hiện cả người; thêm người có dáng và quần áo khác.
- Giữ một lượt mưa 42 để so sánh, thêm lượt mưa 60; giữ góc mặt trời −8° ban đầu. Xem ảnh ngoài trời để quyết định mưa có đủ rõ không, tránh chỉ dựa vào mặt đường phản sáng. Với cảnh tối như 24 và 27, thêm ánh sáng nhẹ vào người thay vì làm cả cảnh sáng trắng.
- Thêm phương tiện ở phía xa và ở làn bên cạnh, kiểm tra xe không chồng thân vào nhau. Cho một số xe con lộ rõ hơn để không chỉ còn nhãn mỏng dưới gầm xe buýt.
- Sau khi sinh lại, xem ảnh gốc cùng nhãn mới; tách nhãn quá nhỏ và ảnh khó ra riêng. Không dùng số nhãn tự sinh để kết luận ảnh đã đủ vật hoặc nhãn đã đúng hoàn toàn.
