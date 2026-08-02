ARCANE BATTLEGROUND

ARCANE BATTLEGROUND là game MOBA 3D trực tuyến được phát triển bằng Unity. Người chơi có thể kết nối qua Photon, tạo hoặc tham gia phòng, chọn đội, chọn tướng và thi đấu trên bản đồ theo góc nhìn từ trên xuống.

Công nghệ sử dụng

Unity – xây dựng gameplay, giao diện, bản đồ và hệ thống vật lý.

C# – ngôn ngữ lập trình chính.

Photon PUN 2 – kết nối nhiều người chơi, quản lý phòng và đồng bộ dữ liệu.

Unity UI – xây dựng giao diện phòng chơi, chọn tướng, HUD và cửa hàng.

Animator – quản lý hoạt ảnh nhân vật và trạng thái chiến đấu.

Blender – chỉnh sửa và xử lý tài nguyên 3D.

Visual Studio – viết và kiểm tra mã nguồn.

Git/GitHub – quản lý phiên bản và cộng tác phát triển.

Chức năng chính

Nhập tên người chơi.

Kết nối với Photon Server.

Tạo phòng và tham gia phòng đang hoạt động.

Lựa chọn Team Blue hoặc Team Red.

Lựa chọn và thay đổi tướng trước trận đấu.

Đồng bộ người chơi và chuyển cảnh khi bắt đầu trận.

Điều khiển nhân vật theo góc nhìn từ trên xuống.

Tấn công cơ bản và sử dụng kỹ năng Q, W, E, R.

Quản lý máu, năng lượng, cấp độ, vàng và kinh nghiệm.

Chiến đấu với lính, quái rừng và công trình.

Mua trang bị và quản lý túi đồ.

Xử lý trạng thái bị hạ gục và hồi sinh.

Hiển thị điểm số, thời gian trận đấu và bản đồ nhỏ.

Yêu cầu hệ thống

Windows 10 hoặc mới hơn.

Unity Hub.

Phiên bản Unity phù hợp với dự án.

Visual Studio có cài workload Game development with Unity.

Kết nối Internet để sử dụng Photon.

Tài khoản Photon và Photon App ID nếu cần cấu hình lại dịch vụ mạng.

Phiên bản Unity chính xác của dự án được ghi trong file ProjectSettings/ProjectVersion.txt.

Hướng dẫn cài đặt và chạy dự án

1. Tải mã nguồn

git clone https://github.com/thanhdat19102005/ARCANE-BATTLEGROUND.git
cd ARCANE-BATTLEGROUND

Hoặc tải dự án bằng nút Code → Download ZIP trên GitHub và giải nén.

2. Mở dự án bằng Unity Hub

Mở Unity Hub.

Chọn Add → Add project from disk.

Chọn thư mục chứa Assets, Packages và ProjectSettings.

Cài đúng phiên bản Unity được ghi trong ProjectSettings/ProjectVersion.txt.

Mở dự án và chờ Unity tải các package cần thiết.

3. Cấu hình Photon PUN 2

Nếu dự án chưa có Photon App ID:

Tạo tài khoản tại Photon Engine.

Tạo một ứng dụng loại Photon PUN.

Sao chép App ID.

Trong Unity, mở tài nguyên PhotonServerSettings.

Dán App ID vào trường App Id PUN và lưu lại.

Không đưa Photon App ID riêng tư hoặc thông tin nhạy cảm lên repository công khai.

4. Mở Scene khởi động

Trong Unity, vào File → Build Settings.

Kiểm tra các Scene đã được thêm vào danh sách.

Mở Scene đầu tiên của trò chơi trong thư mục Assets.

Nhấn Play để chạy thử.

Cách chơi cơ bản

Nhập tên người chơi.

Tạo phòng mới hoặc tham gia phòng có sẵn.

Chọn Team Blue hoặc Team Red.

Chọn tướng và chờ các thành viên hoàn tất lựa chọn.

Chủ phòng nhấn Start Game để bắt đầu trận đấu.

Nhấn chuột lên bản đồ để di chuyển nhân vật.

Sử dụng các phím Q, W, E, R để dùng kỹ năng.

Tiêu diệt lính và quái rừng để nhận vàng và kinh nghiệm.

Mua trang bị để tăng sức mạnh cho nhân vật.

Phối hợp cùng đồng đội để tấn công công trình và hoàn thành điều kiện chiến thắng.

Cấu trúc dự án

ARCANE-BATTLEGROUND/
├── Assets/             # Script, Scene, Prefab, UI, model, animation và âm thanh
├── Packages/           # Các package Unity được sử dụng
├── ProjectSettings/    # Cấu hình của dự án Unity
├── .gitignore
└── README.md

Build game

Trong Unity, chọn File → Build Settings.

Chọn nền tảng Windows, Mac, Linux.

Chọn Windows làm Target Platform.

Nhấn Switch Platform nếu cần.

Kiểm tra danh sách Scene.

Nhấn Build và chọn thư mục lưu bản game.

Lưu ý

Các người chơi nên sử dụng cùng phiên bản game để hạn chế lỗi đồng bộ.

Không xóa các thư mục Assets, Packages hoặc ProjectSettings.

Không đưa các thư mục Library, Temp, Logs và Obj lên GitHub.

Khi thay đổi cấu hình Photon hoặc Scene, cần kiểm tra lại trên nhiều máy.

Tác giả

Lê Thành Đạt

Đề tài: Thiết kế và xây dựng game 3D MOBA trực tuyến ARCANE BATTLEGROUND

Công nghệ chính: Unity, C# và Photon PUN 2

Trạng thái dự án

Dự án đang được phát triển ở mức bản demo phục vụ đồ án chuyên ngành.