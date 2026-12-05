# FPL Fantasy Football Lineup Builder & Optimizer

Ứng dụng lập đội hình Fantasy Premier League cho phép người chơi chọn 15 cầu thủ, tìm đội hình có điểm kỳ vọng cao trong ngân sách, so sánh hai phương án và chia sẻ kết quả. Người có token demo còn có thể chốt đội trước hạn của từng vòng đấu (gameweek, viết tắt là GW) để được tính điểm trên bảng xếp hạng của ứng dụng. Đội hình này độc lập với tài khoản trên trang FPL.

[Chạy thử](#chạy-thử-bằng-docker) · [Sử dụng](#hướng-dẫn-người-chơi) · [Đặc tả](#đặc-tả-kỹ-thuật) · [API](#api-http) · [Vận hành](#vận-hành-theo-vòng-đấu) · [Bàn giao](#triển-khai-và-bàn-giao)

## Chạy thử bằng Docker

Cần Docker Engine đang chạy, Docker Compose và các cổng host 5173, 8000, 5432, 6379 còn trống. Các lệnh dưới đây dùng **PowerShell, tại thư mục gốc repository**. Lần build đầu cần mạng để tải image và dependency. Bộ dữ liệu demo sau đó có thể dùng để kiểm tra luồng chọn cầu thủ và tối ưu mà không cần kết nối FPL.

### 1. Tạo cấu hình, build và khởi động

```powershell
if (!(Test-Path .env)) { Copy-Item .env.example .env }
function fpl { docker compose --env-file .env -f infra/docker-compose.yml @args }
fpl up -d --build
fpl ps
```

Hàm `fpl` viết tắt lệnh Compose trong phiên PowerShell hiện tại. Nếu mở cửa sổ mới, khai báo lại hàm. Compose chạy PostgreSQL 15, Redis 7, FastAPI và Nginx. Nginx phục vụ giao diện ở cổng 5173 và chuyển tiếp `/api/` sang `backend:8000`.

### 2. Tạo bảng và nạp dữ liệu

Image backend chỉ đóng gói thư mục `app/`. Lệnh migration dùng container tạm có cùng cấu hình database với API và gắn mã nguồn ở chế độ chỉ đọc. Chạy từng lệnh, kiểm tra mã thoát bằng 0 trước khi sang bước sau.

```powershell
fpl run --rm --no-deps -v "${PWD}/backend:/app:ro" backend alembic upgrade head
fpl run --rm --no-deps -v "${PWD}/backend:/app:ro" backend alembic current
fpl run --rm --no-deps -v "${PWD}/scripts:/scripts:ro" backend python /scripts/seed_demo_data.py
```

Seed tạo **6 CLB và 36 cầu thủ** với ID riêng và có thể chạy lại. Database demo chỉ có bộ dữ liệu này sẽ chưa có lịch đấu, điểm vòng hoặc bảng xếp hạng. Để dùng dữ liệu mùa giải, khởi tạo **database riêng**, chạy migration rồi dùng các lệnh đồng bộ ở mục vận hành. Tách hai database giúp bộ tối ưu tránh chọn lẫn cầu thủ demo và cầu thủ thật.

### 3. Kiểm tra từ trình duyệt đến database

```powershell
Invoke-RestMethod http://localhost:8000/health
(Invoke-RestMethod 'http://localhost:5173/api/v1/players?page=1&limit=1').total
```

Lệnh đầu phải trả `status = healthy`. Lệnh sau đi qua Nginx, API và PostgreSQL. Với database vừa nạp riêng bộ demo, kết quả phải là `36`. Mở [giao diện](http://localhost:5173) để chọn đội hoặc [Swagger UI](http://localhost:8000/docs) để thử API. Khi kết thúc, dùng `fpl down`. Dữ liệu nằm trong volume `fpl-pgdata` và được dùng lại ở lần khởi động tiếp theo.

## Hướng dẫn người chơi

1. **Lập đội.** Mở danh sách cầu thủ, lọc theo vị trí, CLB hoặc giá. Xem phong độ, tình trạng ra sân và lịch sử trận gần nhất nếu đã đồng bộ thống kê. Trên sân ảo, chọn đội hình chính, xếp thứ tự dự bị rồi chỉ định đội trưởng (C) và đội phó (V). Bản nháp được lưu trong trình duyệt đang dùng.
2. **Tìm phương án tối ưu.** Trong tab tối ưu, nhập ngân sách tính bằng triệu bảng, khóa những cầu thủ cần đá chính, loại các cầu thủ muốn tránh và chọn sơ đồ nếu cần. Khi yêu cầu không có nghiệm, kiểm tra ngân sách và số suất còn trống ở từng vị trí. Chức năng này cần danh sách cầu thủ từ API. Dữ liệu mẫu hiển thị khi mất kết nối khác với bộ demo đã seed vào PostgreSQL.
3. **So sánh trước khi áp dụng.** Tab so sánh đặt đội hiện tại cạnh đội vừa tối ưu, hoặc cạnh đội mẫu khi chưa chạy bộ giải. Xem chênh lệch giá, điểm kỳ vọng và cầu thủ khác nhau rồi mới áp dụng phương án mong muốn.
4. **Chia sẻ.** Đặt tên đội và sao chép liên kết có dạng `#/share/Ab12Cd`. Người nhận mở được bản chụp đã lưu trên server. Có thể kiểm tra bằng cách mở liên kết trong cửa sổ riêng tư.
5. **Chốt đội theo vòng.** Trong phần chuyển nhượng, nhập token demo do người vận hành cấp, chọn GW, kiểm tra 11 người đá chính, 4 dự bị và C/V rồi xác nhận. Kết quả trả về số lượt đã dùng, số lượt còn lại và deadline. Việc chỉnh bản nháp trên sân chưa cập nhật đội đã chốt.
6. **Theo dõi kết quả.** Chọn GW trong lịch thi đấu để xem hai đội, giờ bóng lăn, độ khó và tỷ số. Sau khi có dữ liệu trận và tác vụ tính điểm đã chạy, xem điểm vòng và tổng điểm trên bảng xếp hạng. Dream Team hiển thị đội hình tiêu biểu của vòng đã đồng bộ.

## Đặc tả kỹ thuật

### Thành phần và luồng dữ liệu

| Thành phần | Công nghệ | Trách nhiệm |
|---|---|---|
| Giao diện | React 18, TypeScript, Vite 5, Tailwind CSS, Zustand, TanStack Table/Query, Recharts | Sân ảo, bản nháp trong localStorage, bảng cầu thủ, biểu đồ so sánh và các màn hình theo vòng |
| API | Python 3.11, FastAPI, Uvicorn, Pydantic 2, SQLAlchemy 2 async, asyncpg | Kiểm tra request, truy vấn dữ liệu, chốt đội theo giao dịch và xuất OpenAPI |
| Bộ tối ưu | PuLP, Coin-OR CBC | Giải bài toán chọn đội nguyên nhị phân, chọn XI và C/V từ đội tìm được |
| Dữ liệu | PostgreSQL 15, Alembic, HTTPX | Lưu dữ liệu nghiệp vụ, quản lý phiên bản schema, đọc nguồn Fantasy Premier League |
| Cache và giới hạn tải | Bộ nhớ tiến trình, Redis tùy cấu hình, SlowAPI/limits | Cache lịch đấu và bảng xếp hạng, giới hạn yêu cầu theo IP |
| Build và triển khai | Docker, Nginx, GitHub Actions, AWS | Build SPA và image API, phát hành tài nguyên tĩnh, chạy API và worker |

```mermaid
flowchart LR
    U[Trình duyệt] --> UI[SPA React]
    UI --> API[FastAPI]
    API --> DB[(PostgreSQL)]
    API --> CBC[PuLP / CBC]
    API --> Cache[Memory / Redis]
    FPL[Nguồn FPL] --> W[Worker đồng bộ]
    W --> DB
    DB --> S[Tác vụ tính điểm]
    S --> DB
```

Danh mục CLB và cầu thủ đến từ `bootstrap-static`. Lịch đấu, tỷ số, thống kê thi đấu và Dream Team do các tác vụ theo vòng cập nhật. API đọc các bảng đã đồng bộ để phục vụ giao diện. Riêng khi chốt đội hoặc tính điểm, backend lấy deadline từ FPL và kiểm tra theo UTC. Vì vậy, gọi hai chức năng này vẫn cần truy cập nguồn FPL.

### Quy tắc đội hình và tính điểm

- Đội có 15 ID khác nhau gồm 2 thủ môn (GKP), 5 hậu vệ (DEF), 5 tiền vệ (MID) và 3 tiền đạo (FWD). Mỗi CLB có tối đa 3 người. Backend kiểm tra tổng giá tối đa £100,0 triệu khi chốt đội. API tối ưu nhận ngân sách từ request.
- 11 cầu thủ đá chính gồm một thủ môn. Tám sơ đồ hỗ trợ là `3-4-3`, `3-5-2`, `4-3-3`, `4-4-2`, `4-5-1`, `5-2-3`, `5-3-2` và `5-4-1`. C và V là hai cầu thủ khác nhau thuộc XI.
- Bộ giải chọn 15 người theo điểm kỳ vọng có điều chỉnh độ khó lịch đấu (FDR), giá, CLB, vị trí, trạng thái khả dụng và các ID khóa/loại. Sau đó backend chọn XI trong số sơ đồ được phép. Điểm kỳ vọng phục vụ quyết định trước vòng. Điểm bảng xếp hạng lấy từ thống kê thi đấu thực tế.
- Lần chốt đầu tiên của người chơi chưa có đội trước đó dùng 0 lượt chuyển nhượng. Các lần sau, mỗi ID mới so với đội đã lưu tiêu tốn một lượt, cộng dồn tối đa 3 lượt/GW. Đổi thứ tự hoặc đổi C/V trong cùng 15 người không tiêu lượt. Sau deadline, backend từ chối thay đổi.
- Khi chấm vòng, hệ thống cộng điểm cầu thủ qua các trận của GW, xử lý dự bị theo thứ tự và sơ đồ hợp lệ, nhân đôi điểm đội trưởng hoặc chuyển quyền cho đội phó đủ điều kiện. Kết quả được lưu vào đội của người chơi và khóa lại.

### Bảng dữ liệu và vị trí mã nguồn

| Bảng | Dữ liệu và quan hệ chính |
|---|---|
| `teams`, `players` | CLB, sức mạnh, cầu thủ thuộc CLB, vị trí, giá theo triệu bảng, phong độ, điểm kỳ vọng và tình trạng ra sân |
| `fixtures` | GW, đội nhà/khách, kickoff, độ khó của từng bên, tỷ số và trạng thái kết thúc |
| `player_gameweek_stats` | Thống kê theo cầu thủ và trận, dùng cho lịch sử gần đây và cộng điểm khi một CLB đá nhiều trận trong vòng |
| `shared_lineups` | Mã chia sẻ, tên đội, bản chụp cầu thủ, chi phí, điểm dự kiến và thời điểm tạo |
| `user_gameweek_lineups` | Đội theo người dùng và GW, XI, dự bị, C/V, lượt chuyển nhượng, điểm và trạng thái khóa |
| `dream_teams` | Bản chụp đội hình tiêu biểu theo GW, kết hợp thống kê trận khi trả API |

Điểm bắt đầu khi bảo trì là [router và vòng đời API](backend/app/main.py), [schema request/response](backend/app/schemas), [thuật toán và worker](backend/app/services), [model](backend/app/models), [migration](backend/alembic/versions), [giao diện](frontend/src/App.tsx) và [store đội hình](frontend/src/stores/lineupStore.ts).

## API HTTP

Base URL local là `http://localhost:8000/api/v1`. Các đường dẫn trong bảng đều nối sau tiền tố này. Request và response dùng JSON. Hợp đồng chi tiết theo đúng phiên bản backend đang chạy có tại [OpenAPI JSON](http://localhost:8000/api/v1/openapi.json).

| Phương thức và đường dẫn | Đầu vào chính | Kết quả |
|---|---|---|
| GET `/health` | Không cần tham số | Trạng thái tiến trình, phiên bản và môi trường. Cũng có tại `/health` ngoài tiền tố |
| GET `/teams` | Không cần tham số | Danh sách CLB, tên viết tắt và chỉ số sức mạnh |
| GET `/players` | `position`, `team_id`, `min_cost`, `max_cost`, `search`, `sort_by`, `order`, `page`, `limit` | `{total, page, limit, items}`. Trang đầu là 1, mặc định 50 mục, tối đa 100. Sắp xếp theo `total_points`, `now_cost`, `form` hoặc `expected_points_next` |
| GET `/players/{player_id}/history` | ID dương, `limit` mặc định 5, từ 1 đến 20 | Các trận đã kết thúc có thống kê của cầu thủ, kèm đối thủ, phút, điểm, bàn thắng, kiến tạo và bonus |
| GET `/fixtures` | `gameweek` bắt buộc, từ 1 đến 38 | Danh sách trận, kickoff, FDR, tỷ số và trạng thái |
| GET `/dream-team/{gw}` | GW từ 1 đến 38 | XI, sơ đồ, tổng điểm và MVP. Trả 404 nếu chưa có bản chụp |
| POST `/optimizer/solve` | `budget` > 0, tùy chọn `locked_player_ids`, `excluded_player_ids`, `target_formation` | `status` là `optimal` hoặc `infeasible`. Khi có nghiệm, trả XI, dự bị, tổng giá, điểm kỳ vọng, sơ đồ và C/V |
| POST `/lineups/compare` | `lineup_a_player_ids`, `lineup_b_player_ids`, mỗi danh sách 15 ID | Chỉ số hai đội, chênh giá và điểm kỳ vọng, số người chung và cầu thủ khác nhau |
| POST `/lineups/share` | `lineup_name`, `starting_player_ids`, `bench_player_ids`, `formation`, `captain_id`, `vice_captain_id` | HTTP 201 với `share_code` và bản chụp |
| GET `/lineups/share/{code}` | Mã gồm 6 chữ cái hoặc chữ số | Bản chụp đã lưu để hiển thị trang chia sẻ |
| POST `/transfers/confirm` | Bearer token, `gameweek`, XI, dự bị, sơ đồ và C/V dùng tên trường như khi chia sẻ | ID đội đã lưu, số lượt dùng/còn lại, deadline và trạng thái khóa |
| GET `/leaderboard` | `gameweek`, tùy chọn `sort_by=overall` hoặc `gameweek`, `page`, `limit` tối đa 100 | Danh sách người chơi, hạng, hạng trước, điểm vòng, tổng điểm, đội trưởng và sơ đồ |

**Ví dụ thử từ PowerShell** sau khi đã seed hoặc đồng bộ cầu thủ. Nếu kết quả là `infeasible`, đọc `message` trước khi thay đổi yêu cầu.

```powershell
$api = 'http://localhost:8000/api/v1'
$players = Invoke-RestMethod "$api/players?position=MID&max_cost=8&order=desc&limit=5"
$players.items | Select-Object id, web_name, now_cost, total_points
$body = @{ budget = 100.0; target_formation = '4-4-2' } | ConvertTo-Json
$team = Invoke-RestMethod -Method Post -Uri "$api/optimizer/solve" -ContentType 'application/json' -Body $body
$team | Select-Object status, formation, total_cost, total_expected_points, message
```

HTTP 400 thường báo vi phạm luật đội hình hoặc deadline. HTTP 401 báo token thiếu, sai hoặc hết hạn khi chế độ ghi đã bật. HTTP 404 báo tài nguyên chưa tồn tại, 422 báo đầu vào không hợp lệ. Mặc định mỗi IP được gọi danh sách cầu thủ 60 lần/phút và bộ tối ưu 10 lần/phút. Với 429, chờ theo header `Retry-After`. Với 503, đọc `detail` và log để phân biệt bộ giải bận, nguồn dữ liệu lỗi, kho giới hạn tải lỗi hoặc tính năng ghi đang tắt.

## Cấu hình và phát triển

| Biến | Ý nghĩa khi cấu hình môi trường |
|---|---|
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `POSTGRES_PORT` | Compose dùng các biến này để khởi tạo PostgreSQL và tạo URL kết nối nội bộ. Backend chạy ngoài Docker dùng `DATABASE_URL` dạng `postgresql+asyncpg://user:password@host:port/db` |
| `RDS_HOSTNAME`, `RDS_PORT`, `RDS_DB_NAME`, `RDS_USERNAME`, `RDS_PASSWORD` | Bộ thông tin RDS đầy đủ được ưu tiên hơn `DATABASE_URL` và bật SSL |
| `VITE_API_BASE_URL`, `CORS_ORIGINS` | Biến thứ nhất được Vite nhúng lúc build. Biến thứ hai cho phép origin giao diện gọi API trực tiếp, ví dụ `["http://localhost:5173"]` |
| `FPL_BOOTSTRAP_URL`, `FPL_SYNC_ENABLED`, `FPL_SYNC_INTERVAL_SECONDS` | URL danh mục, bật bộ lập lịch trong tiến trình API, chu kỳ kiểm tra mặc định 21600 giây. Khi đã có worker riêng, giữ cờ của API là `false` |
| `OPTIMIZER_TIME_LIMIT_SECONDS` | Giới hạn thời gian bộ giải, mặc định 10 giây |
| `REDIS_CACHE_ENABLED`, `REDIS_CACHE_URL`, `REDIS_CACHE_TTL_SECONDS` | Cache lịch đấu và bảng xếp hạng mặc định trong bộ nhớ, TTL 300 giây. Khi bật Redis trong Compose, đặt URL thành `redis://redis:6379/0` |
| `RATE_LIMIT_ENABLED`, `RATE_LIMIT_STORAGE_URI` | Mặc định bật và đếm bằng `memory://`. Dùng kho Redis chung khi có nhiều tiến trình/replica để duy trì hạn mức theo IP |
| `GAMEWEEK_DEMO_AUTH_ENABLED`, `GAMEWEEK_DEMO_TOKEN_SECRET` | Bật ghi đội bằng token demo và cung cấp khóa ký bí mật ít nhất 32 ký tự. Chỉ backend và người cấp token cần khóa |
| `LOG_LEVEL`, `CLOUDWATCH_LOGGING_ENABLED`, `CLOUDWATCH_LOG_GROUP`, `AWS_REGION` | Log cục bộ mặc định mức INFO. Có thể gửi log tới CloudWatch bằng quyền IAM của instance |

File `.env` ở thư mục gốc cung cấp giá trị nội suy cho Compose. Chỉ những biến được khai báo trong `services.backend.environment` mới được truyền qua cơ chế này. Ví dụ, để mở chức năng chốt đội trong Docker local, thêm hai dòng ánh xạ dưới đây vào phần `environment` của dịch vụ `backend` trong cấu hình Compose dùng riêng tại máy. Đặt hai giá trị thật trong `.env`, giữ kín khóa ký, rồi tạo lại container và cấp token cho từng người.

```yaml
GAMEWEEK_DEMO_AUTH_ENABLED: ${GAMEWEEK_DEMO_AUTH_ENABLED:-false}
GAMEWEEK_DEMO_TOKEN_SECRET: ${GAMEWEEK_DEMO_TOKEN_SECRET}
```

```powershell
fpl up -d --force-recreate backend
fpl exec backend python -m app.core.gameweek_auth --user-id 1 --hours 24
```

Đưa token được in ra cho người chơi qua kênh riêng. Khi tích hợp API, gửi `Authorization: Bearer <token>`. Token đại diện cho một ID demo trong ứng dụng.

**Phát triển frontend.** Dùng Node.js 20, giữ API local đang chạy, dừng frontend Compose để giải phóng cổng 5173. Proxy Vite trong repository đang trỏ tới backend từ xa. Đặt URL tuyệt đối như dưới đây để thử đúng dữ liệu local.

```powershell
fpl stop frontend
Set-Location frontend
npm ci
$env:VITE_API_BASE_URL = 'http://localhost:8000/api/v1'
npm run dev
```

**Kiểm tra trước khi bàn giao.** Trong `frontend/`, chạy `npm run typecheck`, `npm test`, `npm run build`. Trong `backend/`, dùng môi trường ảo Python 3.11 riêng, chạy `python -m pip install -r requirements-dev.txt` và `python -m pytest tests -q`. Các bộ test PostgreSQL cần database kiểm thử riêng. Tham khảo [script chạy suite PostgreSQL](scripts/acceptance/run_postgres_suites.sh) để biết điều kiện kết nối. Với thay đổi giao diện hoặc triển khai, thử lại cả đường dẫn qua Nginx và một lần giải đội hình như ở trên.

## Vận hành theo vòng đấu

Các lệnh dưới đây dùng hàm `fpl` tại thư mục gốc, trên **database mùa giải đã migration**. Trên EC2, có thể chạy cùng module bằng `docker exec fpl-backend python -m ...` qua phiên SSM được cấp quyền.

| Thời điểm | Lệnh | Kết quả cần kiểm tra |
|---|---|---|
| Nạp danh mục lần đầu hoặc làm mới | `fpl exec backend python -m app.services.fpl_sync` | Log có số CLB và cầu thủ đã xử lý. API danh mục trả dữ liệu |
| Trước vòng hoặc sau đổi lịch | `fpl exec backend python -m app.services.fixture_sync` | Lịch trận, FDR, tình trạng cầu thủ được cập nhật |
| Khi có dữ liệu trận | `fpl exec backend python -m app.services.live_match_sync --gameweek 2` | Kiểm tra kết quả và thống kê GW 2. Thay 2 bằng vòng cần xử lý |
| Sau khi tất cả trận của vòng kết thúc và đã đồng bộ | `fpl exec backend python -m app.services.gameweek_service --score-gameweek 2` | Backend kiểm tra deadline, trạng thái trận và độ phủ thống kê, chấm rồi khóa đội. Đọc lại `/leaderboard?gameweek=2` |

Worker `app.services.cron_scheduler` kiểm tra FPL ngay khi chạy và sau mỗi chu kỳ, chỉ đồng bộ danh mục khi nhận diện thay đổi vòng. Chạy một scheduler cho nhiệm vụ này. Lịch cập nhật trận qua EventBridge → SSM có định nghĩa Terraform riêng. Khi nhận bàn giao, kiểm tra lịch đã được tạo, trạng thái bật và lần thực thi gần nhất trong đúng tài khoản AWS. Đối chiếu tác vụ chấm điểm riêng với lịch đang vận hành. [Runbook EventBridge](infra/aws/README_SCHEDULER.md)

### Chẩn đoán sự cố

| Hiện tượng | Kiểm tra và xử lý |
|---|---|
| UI mở được nhưng báo dữ liệu mẫu hoặc không tối ưu được | Gọi `/api/v1/players?limit=1` qua cổng 5173 và trực tiếp qua 8000. Nếu chỉ cổng 5173 lỗi, kiểm tra Nginx/Vite và API base. Nếu API trả 500 hoặc tổng bằng 0, kiểm tra migration, database đích và seed/sync |
| Backend khởi động nhưng truy vấn lỗi | Xem `fpl ps`, `fpl logs --tail=100 backend postgres` và `alembic current` theo lệnh migration phía trên. Health chỉ xác nhận tiến trình phản hồi |
| Lịch hoặc bảng xếp hạng cũ | Kiểm tra GW, log lần sync, trạng thái kết thúc từng trận và lần chấm điểm. Cache lịch/bảng xếp hạng có TTL mặc định 5 phút, cache kết quả tối ưu trong mỗi tiến trình có TTL 15 phút |
| Chốt đội thất bại | Đọc status và `detail`, kiểm tra token, cờ xác thực, khóa ký, deadline UTC, 15 ID, giá hiện tại và lượt chuyển còn lại. Nếu không lấy được deadline, khôi phục kết nối đến FPL rồi thử lại |
| Sau deploy, UI lỗi CORS hoặc API trả 502 | Kiểm tra URL API đã nhúng khi build và origin được phép. Trên EC2 kiểm tra Caddy, container API và health trên loopback. Đối chiếu log GitHub Actions và kết quả SSM |

## Triển khai và bàn giao

### Luồng phát hành AWS

Workflow [CI/CD](.github/workflows/ci_cd.yml) xử lý pull request vào `main`, push lên `main` và chạy thủ công. PR chạy typecheck, test và build frontend. Với PR thay đổi backend, workflow [kiểm thử backend](.github/workflows/test_backend.yml) chạy riêng. Với push hoặc lượt chạy thủ công, đối chiếu kết quả build frontend, các job deploy và smoke test. Đặt repository variable `AWS_DEPLOY_ENABLED=false` khi cần chạy pipeline mà không phát hành lên AWS.

- **Frontend.** CI build SPA với `API_BASE_URL`, đồng bộ `dist/` lên S3 và invalidation CloudFront. Khi đổi domain API, build lại frontend và cập nhật CORS. [Cấu hình CloudFront](infra/aws/cloudfront_setup.md)
- **Backend.** CI đẩy image gắn commit SHA lên ECR rồi dùng SSM khởi chạy `fpl-backend` và `fpl-worker` trên EC2. Caddy nhận HTTPS và chuyển tới API bind ở `127.0.0.1:8000`. Cả hai container đọc `/opt/fpl/backend.env`. Migration là bước vận hành riêng, cần chạy từ bộ migration cùng phiên bản với bản phát hành. [Quy trình nghiệm thu backend](infra/aws/acceptance_p2p3_backend.md)
- **Quyền và cấu hình đích.** GitHub dùng OIDC để nhận IAM role qua secret `AWS_ROLE_ARN`. Đối chiếu các repository variable `AWS_REGION`, `S3_BUCKET_NAME`, `CLOUDFRONT_DISTRIBUTION_ID`, `SITE_URL`, `API_BASE_URL`, `API_HEALTH_URL`, `ECR_REPOSITORY` và `EC2_INSTANCE_ID` với tài khoản nhận bàn giao trước khi bật deploy. Workflow có giá trị dự phòng gắn với hạ tầng của dự án. [Cấu hình RDS](infra/aws/rds_setup.md) · [Security groups](infra/aws/security_groups.md)

### Checklist cho bên giao và bên nhận

| Hạng mục | Bằng chứng cần trao đổi hoặc kiểm tra |
|---|---|
| Phiên bản | Ghi nhánh, commit SHA, image tag ECR, lần chạy Actions, revision Alembic hiện tại, URL frontend/API và GW đã đồng bộ/chấm gần nhất |
| Quyền truy cập | Bên nhận kiểm tra quyền repo/Actions, IAM role, SSM vào EC2, RDS, S3, CloudFront, log và cảnh báo chi phí. Chuyển quyền truy cập cấu hình qua kênh quản lý bí mật của nhóm |
| Dữ liệu và khôi phục | Trước migration, ghi nhận snapshot RDS hoặc bản `pg_dump`, thời gian và phiên bản schema. Thử phục hồi vào database riêng, chạy `alembic current`, đối chiếu số đội đã lưu và mở một mã chia sẻ đã biết |
| Phát hành và quay lui | Ghi lại SHA backend và bản build frontend đang tốt. Nếu release lỗi, triển khai lại image API **và worker** theo SHA trước, phát hành lại bundle tương ứng và invalidation CloudFront. Kiểm tra tương thích schema trước khi quay lui ứng dụng. Nếu phải khôi phục dữ liệu, đánh giá các lượt chốt đội phát sinh sau bản sao lưu |
| Nghiệm thu | Bên nhận tự dựng local, kiểm tra danh mục, giải đội có đủ 11+4, mở liên kết chia sẻ trên trình duyệt khác. Trên môi trường nghiệm thu có token và dữ liệu vòng, chốt đội trước deadline, chạy sync/chấm cho vòng đã kết thúc rồi đối chiếu điểm trên bảng xếp hạng |
| Trực vận hành | Ghi người phụ trách API/dữ liệu, thuật toán, frontend và AWS, kênh báo sự cố, lịch worker theo UTC, nơi xem log, chính sách giữ backup và người có quyền phục hồi |

Tài liệu đi kèm gồm [đặc tả nghiệp vụ](docs/PROJECT_SSOT.md), [kiến trúc cloud](docs/CLOUD_ARCHITECTURE.md), [kịch bản demo](docs/DEMO_SCENARIOS.md) và [báo cáo chi phí](docs/COST_REPORT.md). Dùng số liệu billing, trạng thái lịch và phiên bản triển khai của môi trường nhận bàn giao để hoàn tất biên bản.
