# ValleyOfCubes - Thông tin dự án

Dựa trên phân tích source code, dưới đây là tài liệu tổng quan về dự án game **ValleyOfCubes**.

## 1. Tổng quan
Đây là một tựa game dạng **Endless Jumper** (Nhảy vô tận). Người chơi điều khiển một khối lập phương (Cube) nhảy qua các cột trụ được sinh ra liên tục để ghi điểm. Game kết thúc khi khối Cube rơi xuống vực.

## 2. Cấu trúc Project
Dưới đây là cấu trúc toàn bộ dự án, bao gồm các thư mục hệ thống của Unity và tài nguyên Game:

```text
Project_Root/
├── .vs/              # Thư mục cấu hình Visual Studio (Tự sinh ra).
├── Library/          # (Quan trọng) Thư viện cache của Unity. Không cần copy khi backup.
├── Logs/             # Chứa log lỗi của Unity Editor.
├── Packages/         # Chứa configuration của các Package đã cài (ví dụ: TextMeshPro).
├── ProjectSettings/  # Chứa toàn bộ cài đặt của game:
│   ├── EditorBuildSettings  # Setup các Scene sẽ được Build.
│   ├── InputManager         # Cài đặt phím bấm (Input).
│   ├── TagManager           # Quản lý Tag và Layer (Va chạm).
│   └── ... (Các setting khác về Audio, Physics, Graphic).
├── Assets/           # (Quan trọng nhất) Chứa toàn bộ mã nguồn và tài nguyên game:
│   ├── Animations/
│   │   └── (Chứa Animation Controller & Clip)
│   ├── External assets/
│   │   └── CurvedLine_2016_03_11/  # Plugin vẽ đường cong (dùng cho Trajectory).
│   ├── Materials/       # Vật liệu (Màu sắc, độ bóng).
│   ├── Prefabs/         # Các Object mẫu:
│   │   └── Piller.prefab # Mẫu cột trụ.
│   ├── Scenes/          # Các màn chơi:
│   │   └── Main.unity    # Scene chính của game.
│   ├── Scripts/         # Mã nguồn C#: 
│   │   ├── GameManager_jumpcube.cs
│   │   ├── CubeBehaviour.cs
│   │   ├── PillarBehaviour.cs
│   │   └── CameraBehaviour.cs
│   ├── Sprites/         # Hình ảnh 2D (UI Button, Icon).
│   └── TextMesh Pro/    # Thư viện font chữ.
├── VallyOfCubes.sln  # File Solution để mở code bằng Visual Studio.
└── Assembly-CSharp.csproj # File Project C#.
```

### Chi tiết các thư mục gốc quan trọng:
1.  **`Assets`**: Đây là nơi bạn sẽ làm việc chính. Mọi tài nguyên như Code, Hình ảnh, m thanh đều nằm ở đây.
2.  **`Library`**: Thư mục này rất nặng (hàng GB) vì chứa dữ liệu đã được Unity xử lý (Imported Assets). **Lưu ý**: Khi copy project sang máy khác, bạn **không cần** copy thư mục này, Unity sẽ tự tạo lại.
3.  **`ProjectSettings`**: Chứa các thiết lập như độ phân giải, phím bấm, thứ tự màn chơi. Nếu mất thư mục này, game sẽ bị reset về setting mặc định.
4. Các script chính trong thư mục `Assets/Scripts` và chức năng của chúng:
| Tên File | Chức năng & Nhiệm vụ |
| :--- | :--- |
| **`GameManager_jumpcube.cs`** | **Bộ não của game**. Quản lý vòng đời game (Start, Game Over, Restart), sinh cột trụ (`makingPillars`), tính điểm (`scoreUp`), và cập nhật UI. |
| **`CubeBehaviour.cs`** | **Điều khiển nhân vật**. Xử lý thao tác kéo thả chuột để tính lực nhảy, vẽ đường dự đoán (Trajectory) và thực hiện cú nhảy. |
| **`PillarBehaviour.cs`** | **Xử lý cột trụ**. Gắn trên mỗi cột để phát hiện va chạm. Khi Cube chạm vào, nó báo cho GameManager để cộng điểm. |
| **`CameraBehaviour.cs`** | **Camera Follow**. Điều khiển camera di chuyển theo nhân vật, đảm bảo camera luôn tiến về phía trước theo trục Z. |

## 3. Hướng dẫn chơi & Phím tắt
Game được thiết kế cho thao tác **Chuột** (PC) hoặc **Cảm ứng** (Mobile).

- **Thao tác**: Giữ chuột trái (hoặc chạm giữ) và kéo.
- **Cơ chế**: Kéo ngược hướng muốn nhảy để tích lực (giống bắn súng cao su). Một đường kẻ dự đoán sẽ hiện ra.
- **Thực hiện nhảy**: Thả chuột ra để khối Cube nhảy theo lực đã tích.
- **Lưu ý**: Chỉ có thể nhảy khi khối Cube đang đứng yên trên mặt cột.

## 4. Cơ chế Tính Điểm & Level
Dựa trên logic trong file `GameManager_jumpcube.cs` và `PillarBehaviour.cs`:

### a. Số lần nhảy (Jump)
- Biến `jumps` đếm số lượng cột trụ mà người chơi đã **đặt chân lên**.
- Trên màn hình hiển thị: **Jump = Tổng số cột đã chạm - 1**.
- Tức là nếu bạn đang đứng ở cột xuất phát (Cột 1), Jump = 0. Khi nhảy sang Cột 2, Jump = 1.

### b. Điểm số (Score)
Cơ chế điểm không phải là cộng cố định (+1) mà là **cộng dồn theo thứ tự cột**:
- Mỗi cột trụ sinh ra được gán một giá trị (Score) bằng **số thứ tự** của nó.
    - Cột 1: Giá trị 1
    - Cột 2: Giá trị 2
    - ...
    - Cột N: Giá trị N
- Khi nhảy lên một cột, điểm số (Score) sẽ được cộng thêm giá trị của cột đó.
- **Công thức**: `Tổng Score = Tổng giá trị các cột đã đi qua`.

**Ví dụ minh họa:**
1.  Bắt đầu tại Cột 1: Score = 1. (UI chưa hiển thị)
2.  Nhảy sang Cột 2 (Jump 1): Score = 1 + 2 = **3**.
3.  Nhảy sang Cột 3 (Jump 2): Score = 3 + 3 = **6**.
4.  Nhảy sang Cột 4 (Jump 3): Score = 6 + 4 = **10**.

=> **Điểm thưởng**: Chính là việc cột càng xa thì giá trị cộng thêm càng lớn, giúp điểm số tăng nhanh hơn so với số lần nhảy.

## 5. Hướng dẫn Cài đặt & Setup (Cho Báo Cáo)
Thông tin này cần thiết để người khác có thể chạy được source code của bạn.

### Yêu cầu hệ thống:
- **Unity Editor Version**: `6000.0.36f1` (Unity 6).
- **Ngôn ngữ**: C# (.NET Standard 2.1).
- **IDE Khuyên dùng**: Visual Studio 2022 hoặc Visual Studio Code.

### Các bước cài đặt:
1.  **Cài đặt Unity Hub**: Tải từ trang chủ Unity.
2.  **Cài đặt Editor**: Trong Unity Hub, vào mục Installs -> Install Editor -> Tìm version `6000.0.36f1` (hoặc version mới nhất của Unity 6).
3.  **Add Project**:
    - Mở Unity Hub -> Projects -> Add.
    - Trỏ đường dẫn đến thư mục `ValleyOfCubes`.
4.  **Mở Game**:
    - Nhấn vào tên project trong danh sách của Unity Hub.
    - Đợi Unity Import Assets (Lần đầu có thể mất 5-10 phút).
5.  **Chạy thử**:
    - Vào tab **Project** (bên dưới) -> **Assets** -> **Scenes**.
    - Click đúp vào `Main.unity` (hoặc tên scene tương tự) để mở màn chơi.
    - Nhấn nút **Play** (Tam giác) ở trên cùng để chơi.

## 6. Gợi ý mở rộng (Future Work)
Phần này hữu ích dể đưa vào phần "Kết luận & Hướng phát triển" trong đồ án:
-   **Đa dạng hóa Gameplay**: Thêm các item hỗ trợ (tăng lực nhảy, nam châm hút điểm).
-   **Skin Shop**: Dùng điểm tích lũy để mua màu sắc mới cho Cube (hiện tại `Materials` đang đơn giản).
-   **Hiệu ứng âm thanh**: Cải thiện âm thanh khi nhảy và va chạm để tăng cảm giác (Juice).
-   **Map Generator tối ưu hơn**: Hiện tại `makingPillars` sinh random đơn giản, có thể nâng cấp thuật toán để tạo ra các thế bài khó hơn nhưng vẫn giải được (Procedural Generation).


---

## 7. Lưu đồ Thuật toán (Flowchart)
Dưới đây là hình ảnh lưu đồ logic của hai chức năng quan trọng nhất: Khởi tạo Map (`makingPillars`) và Tính Điểm.

### a. Logic sinh Cột (Procedural Generation)
![Flowchart Map Generation](guide/flowchart_procedural_generation.png)
```mermaid
graph TD
    A[Start Game] --> B{Vòng lặp i = 0 -> PillarsToMake}
    B -->|True| C[Instantiate Pillar Prefab]
    C --> D[Set Parent -> PillarHolder]
    D --> E[Set Score = i + 1]
    E --> F[Tính vị trí tiếp theo: <br/>X random (-8, -4) <br/>Z += random (min, max)]
    F --> B
    B -->|False| G[Hoàn tất khởi tạo Map đầu game]
```

### b. Logic Tính Điểm & Xử lý khi nhảy
![Flowchart Scoring Logic](guide/flowchart_scoring_logic.png)
```mermaid
graph TD
    A[Cube chạm vào Pillar] --> B{Đã nhận điểm chưa?}
    B -->|Chưa| C[GameManager.scoreUp(point)]
    C --> D[Cộng Score += point]
    D --> E[Tăng Jump Count]
    E --> F{Điểm > 1?}
    F -->|True| G[Play Audio & Update UI]
    G --> H[Destroy các cột cũ phía sau]
    H --> I[Sinh thêm cột mới (Endless)]
    F -->|False| J[Không làm gì thêm]
```


## 8. Khó khăn & Giải pháp (Technical Challenges)
Trong quá trình phát triển, nhóm đã gặp phải các vấn đề kỹ thuật và giải quyết như sau:

### Vấn đề 1: Dự đoán đường bay của nhân vật (Trajectory Prediction)
-   **Khó khăn**: Người chơi rất khó căn lực nhảy nếu không nhìn thấy trước được quỹ đạo, dẫn đến trải nghiệm game ức chế.
-   **Giải pháp**: Áp dụng công thức vật lý ném xiên để vẽ đường tham chiếu.
    -   Sử dụng công thức: `Position = Start + Velocity*t + 0.5*Gravity*t*t`.
    -   Hiện thực hóa trong hàm `PlotTrajectory` (File: `CubeBehaviour.cs`), vẽ các điểm nhỏ để tạo thành đường cong hướng dẫn.

### Vấn đề 2: Tối ưu hiệu năng cho Map vô tận
-   **Khó khăn**: Nếu cứ sinh cột trụ mãi mà không xóa, bộ nhớ (RAM) sẽ bị đầy làm game bị giật lag trên thiết bị yếu.
-   **Giải pháp**: Kỹ thuật **Object Pooling / Destroy on pass**.
    -   Khi người chơi nhảy qua cột mới, hệ thống sẽ kiểm tra và hủy (Destroy) các cột cũ đã đi qua (File `GameManager_jumpcube.cs` dòng 53).
    -   Đồng thời sinh cuốn chiếu các cột mới ở phía xa (`makingPillars_later`) để duy trì số lượng cột ổn định trong Scene.

## 9. Kết quả đạt được (Demo)
*Lưu ý: Bạn hãy chạy game, chụp màn hình và dán ảnh vào các vị trí dưới đây để hoàn thiện báo cáo.*

### Hình ảnh Gameplay
*(Chụp cảnh lúc nhân vật đang căn lực nhảy hoặc đang bay trên không)*
![Gameplay Screenshot](placeholders/gameplay.png)

### Hình ảnh Game Over
*(Chụp giao diện khi thua, hiển thị bảng điểm Best Score)*
![GameOver Screenshot](placeholders/gameover.png)
