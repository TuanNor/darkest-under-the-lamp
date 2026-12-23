# Dưới Đèn — Darkest Under the Lamp

**Tiếng Việt** · [English](#english)

![Ghim bóng chiếc ghế thành khối đặc rồi bước lên](media/gameplay.gif)

Game giải đố góc nhìn thứ nhất. Bạn cầm một cây đèn trong rạp múa rối bóng bỏ hoang. **Bóng tối phía sau mọi vật dưới đèn của bạn là khối rắn.** Dịch đèn để nắn bóng thành cầu, thành bậc, thành tường, ghim nó lại rồi bước lên. Giọng ông Bầu trên đĩa than dẫn đường cho bạn, nhưng lời ông không khớp với những gì người học trò cũ đã viết trong bóng tối.

**[⬇ Tải bản Windows (bản 1.2, khoảng 54 MB)](https://github.com/TuanNor/darkest-under-the-lamp/raw/main/download/DarkestUnderTheLamp_v1.2_Windows.zip)**: giải nén rồi chạy `DarkestUnderTheLamp.exe` (Windows 10/11 64-bit). Nếu Windows cảnh báo vì file chưa ký số, bấm "More info" rồi "Run anyway".

| | |
|---|---|
| Thể loại | Giải đố góc nhìn thứ nhất, kể chuyện bằng môi trường |
| Nội dung | 100 màn, 5 hồi, 3 cái kết (1 kết thường, 2 kết phải tự tìm ra) |
| Nền tảng | Windows, chuột và bàn phím |
| Công cụ | Unity 6 (URP), Blender, giọng đọc tổng hợp |
| Ngôn ngữ | Tiếng Việt (lời thoại có lồng tiếng) |

## Bốn trụ cột thiết kế

1. **Bóng là vật**: bóng không phải hiệu ứng mà là khối đặc, đứng lên được, chặn được.
2. **Một cây đèn, nhiều nghĩa**: chỉ có đúng một công cụ. Nâng, hạ, đưa đèn ra xa người là cả bộ kỹ năng.
3. **Kể bằng bóng tối**: không có cảnh cắt, truyện nằm trong phòng và trong chữ viết ở chỗ tối.
4. **Tin người chơi**: không có chữ gợi ý, dạy luật bằng cách bày phòng.

## Có gì mới trong bản 1.2

| Phần | Thay đổi |
|---|---|
| **Hướng dẫn mở đầu** | Màn 1 thành màn tập: mỗi lần hiện một bước (nhìn quanh, đi, nhảy, ngồi, nâng hạ đèn, ghim bóng, bước lên khối bóng), làm đúng thì tự sang bước sau. Bấm Enter để bỏ qua. |
| **Ngồi bằng Ctrl** | Bấm Ctrl hoặc C để ngồi / đứng. |
| **Chữ dễ đọc hơn** | Chữ trên phím không còn bị bóp nhỏ, phím rộng theo chữ; chữ gợi ý đổi sang phông dễ đọc hơn; bảng tên màn và bộ đếm ghim không còn sát mép màn hình. |
| **Bụi** | Bớt bụi và chỉ hạt gần đèn mới sáng, không còn chấm lấm tấm khắp màn hình. |

## Có gì mới trong bản 1.1

| Phần | Thay đổi |
|---|---|
| **Vé vàng** | Mỗi màn có một số ghim mục tiêu, bằng số ghim ít nhất mà máy giải tự động tìm được. Lần chơi đầu không hiện gì. Qua màn rồi, game mới cho biết bạn đã dùng bao nhiêu ghim và mục tiêu là bao nhiêu. Chơi lại thì có bộ đếm ở góc trên phải. Màn chọn màn ghi "VÉ VÀNG" hoặc kỷ lục của bạn, kèm tổng số vé vàng đã có. |
| **Tông màu theo hồi** | Hồi 1 màu hổ phách ấm, Hồi 2 nâu hồng bụi, Hồi 3 như phim cũ phai màu, Hồi 4 đêm lạnh, Hồi 5 đỏ nhung và vàng sân khấu. Màu chuyển dần khi bạn bước sang hồi mới. Có thêm bloom nhẹ, viền tối và hạt phim. |
| **Bụi trong quầng đèn** | Bụi lơ lửng chỉ sáng lên khi nằm trong ánh đèn, nên nhìn thấy được quầng sáng của đèn. |

![Chọn màn với vé vàng](media/level-select.jpg)
![Bộ đếm ghim khi chơi lại một màn](media/pin-counter.jpg)

## Ghi chú thiết kế: vì sao làm "vé vàng"

- **Vấn đề:** người chơi giỏi giải xong một màn là hết việc với màn đó. Chiều sâu của luật ghim (mỗi lúc chỉ giữ được một khối bóng) không được thưởng.
- **Quyết định:** không thêm luật mới, mà đo bằng thứ người chơi đã hiểu: số lần ghim. Mục tiêu lấy từ máy giải tự viết: nó thử từng lần ghim, dựng đúng khối bóng như trong game, rồi tìm xem từ đó đi tới được những vùng nào, cho tới khi chạm cửa ra. Máy giải chưa chứng minh được màn nào thì màn đó không có vé vàng, để không bao giờ đặt ra một mục tiêu không đạt được.
- **Giữ trụ cột "Tin người chơi":** lần chơi đầu không có con số nào trên màn hình. Mục tiêu chỉ hiện sau khi đã qua màn, như một lời mời quay lại chứ không phải gợi ý.
- **Phủ:** 96/100 màn có vé vàng. Bốn màn không có: một màn dùng bóng của bóng (máy giải chưa mô phỏng), hai màn có cổng khung mà máy giải coi là mở sẵn, và màn truyện cuối.

## Điều khiển

| Phím | Việc |
|---|---|
| W A S D | Đi lại |
| Space | Nhảy |
| C | Ngồi xuống / đứng lên |
| Chuột trái | Ghim bóng của vật viền đỏ thành khối đặc (mỗi lúc một khối) |
| Con lăn | Nâng / hạ đèn |
| Chuột phải | Giữ để đưa đèn ra xa người |
| E | Dùng dây chuông, tay quay, gương, dây đèn |
| F | Bật / tắt đèn |
| Z | Hoàn tác |
| R | Làm lại màn |
| Esc | Tạm dừng |

## Ảnh

| | |
|---|---|
| ![Menu chính](media/menu.jpg) | ![Hồi 5](media/act5.jpg) |
| ![Máy hát ở màn 100](media/gramophone.jpg) | ![Thẻ kết](media/ending.jpg) |

## Vai trò

Tuấn (TuanNor): ý tưởng, game design, cốt truyện, thiết kế 100 màn, cân bằng độ khó bằng máy giải, art direction và audio direction. Lập trình, mô hình 3D và giọng đọc làm cùng công cụ AI.

Portfolio: [tuannor.github.io](https://tuannor.github.io)

---

## English

A first-person puzzle game. You hold a lamp inside an abandoned shadow-puppet theatre, and **the darkness behind everything under your lamp is solid.** Move the lamp to stretch a shadow into a bridge, a step or a wall, pin it, then walk on it. Old Mr. Bầu guides you from a gramophone record, but what he says doesn't match what his former apprentice wrote in the dark.

**[⬇ Download for Windows (v1.2, about 54 MB)](https://github.com/TuanNor/darkest-under-the-lamp/raw/main/download/DarkestUnderTheLamp_v1.2_Windows.zip)**: unzip and run `DarkestUnderTheLamp.exe`. In-game text and voice are in Vietnamese.

- 100 levels across 5 acts, 3 endings (two of them hidden).
- **New in 1.2:** a step-by-step tutorial in level 1 (skip with Enter), crouch on Ctrl as well as C, more legible key prompts and HUD.
- **New in 1.1: Golden Tickets.** Each level has a pin target equal to the fewest pins an automated solver could find. Nothing is shown on your first play; after clearing a level you see your pin count and the target, and replays show a pin counter. 96 of 100 levels have a target; levels the solver could not prove get none, so no target is ever impossible.
- **New in 1.1: per-act colour grading** (warm amber → dusty rose → faded film → cold night → velvet red), soft bloom, vignette, film grain, and dust that only shows inside the lamp's light.

Role: concept, game design, story, level design for all 100 levels, solver-based difficulty tuning, art and audio direction. Programming, 3D models and voice made with AI tools.
