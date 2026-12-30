# Kế hoạch: Rust proxy discovery → Muse2API

**Trạng thái: ĐỀ XUẤT — CHỜ ANDY DUYỆT.** Chỉ tạo fork, đọc source và viết kế hoạch; chưa triển khai connector, chưa thu thập/kiểm tra proxy thật, chưa tạo lịch chạy hoặc nhập proxy production.

## 1. Mục tiêu và ranh giới

Andy muốn sản phẩm tự tìm proxy được công bố miễn phí, tự lọc và tự cập nhật vào Proxy Pool của Muse2API trên máy B. Ưu tiên nhẹ, giữ Rust, ít RAM/CPU/băng thông, không cần chép danh sách thủ công. Việc nâng Muse2API hiện hữu là công việc riêng, không chứng minh connector đã hoạt động.

Bản đầu:
- Một executable Rust chạy một lượt rồi thoát trên cùng máy với Muse2API; Windows Task Scheduler lên lịch và chống overlap. Không Redis, database server, daemon mới, MCP, dashboard, Docker hay AI inference.
- Tái sử dụng scraper/checker và dependencies có sẵn. Kho Proxy và health/recovery hiện hữu của Muse2API là đích, không viết kho thứ hai.
- Thu thập public HTTPS lists được duyệt, không quét dải IP/cổng hoặc mở rộng CIDR. Chỉ HTTP CONNECT và SOCKS5 public IPv4 literal; chưa hỗ trợ SOCKS4/IPv6/hostname/user:password/public VPN credentials.
- Connector không gọi auto-assign, sửa account, login Muse, reset VM, xoay tài khoản hay né CAPTCHA/quota/block/vùng. Native pool có account side effects được nêu riêng bên dưới.
- Không cam kết proxy luôn có, luôn an toàn hoặc đạt một số lượng tối thiểu. Không tìm được proxy đạt thì báo đúng kết quả, không hạ tiêu chuẩn.

## 2. Source đã đọc và các đính chính

- Fork gốc: `monosans/proxy-scraper-checker`, revision `436e794e00813a3eb9b5d24977fbc006e017db9d`, MIT. Runtime pipeline ở `src/main.rs`, nguồn/parser ở `src/scraper.rs`, `src/parsers.rs`, HTTP/check ở `src/http.rs`, `src/proxy.rs`, `src/checker.rs`, output ở `src/output.rs`.
- **Muse đúng là `HadesDev99/muse2api`**, stable `v2.4.0`, commit `faa2f98c3d72f6b83ca9805f10a83765343c39dc`. Không dùng hợp đồng từ upstream `czg86389-hub` cũ. V2.4.0 đã có Proxy Pool độc lập, CRUD, batch, test, sweep/recovery, quality score và account migration.
- Máy B dùng bản managed giữ bảo vệ cũ: API key không được vào Admin; mật khẩu quản trị/session là đường hiện có. Không đưa địa chỉ máy, cookie, password, config riêng hoặc dữ liệu account vào public repo này.
- Source review không phải benchmark hoặc runtime test. Các giới hạn bên dưới là giá trị đề xuất, chưa đo.

Nguồn Muse cố định:
- [Request schemas và auth](https://github.com/HadesDev99/muse2api/blob/faa2f98c3d72f6b83ca9805f10a83765343c39dc/src/muse2api/app.py)
- [Proxy Pool persistence/check/recovery/selection](https://github.com/HadesDev99/muse2api/blob/faa2f98c3d72f6b83ca9805f10a83765343c39dc/src/muse2api/proxy_pool.py)
- [URL normalization](https://github.com/HadesDev99/muse2api/blob/faa2f98c3d72f6b83ca9805f10a83765343c39dc/src/muse2api/proxy.py)
- [Tests hiện hữu](https://github.com/HadesDev99/muse2api/blob/faa2f98c3d72f6b83ca9805f10a83765343c39dc/tests/test_proxy_pool.py)

## 3. Hợp đồng cập nhật danh sách healthy

### Xác thực và transport

1. Chạy tại B, gọi loopback Admin origin cố định, không mở cổng mới. HTTP loopback chỉ được dùng trong máy theo mô hình triển khai hiện hữu; Admin ở xa phải HTTPS xác minh chứng chỉ.
2. `POST /admin/auth/login`, JSON `{ "secret": "<provisioned-admin-password>" }`; giữ đúng cookie `m2a_admin_session` trong RAM, chỉ gửi về đúng origin. Request ghi có `Origin` cùng origin. Không dùng bearer API key, không tắt managed auth.
3. Secret provision riêng bằng cơ chế bảo vệ Windows/ACL phù hợp identity chạy task; không argv, Git, TOML thường, stdout hay log. Không tự đọc toàn bộ deployment config. Hiện chưa có token giới hạn chỉ proxy: connector dùng Admin session là rủi ro quyền rộng phải được duyệt. Bản đầu không tự đổi auth của Muse.
4. Admin client riêng, không đi qua candidate proxy/system proxy, không redirect, không middleware tự retry write. Cookie không bao giờ gửi tới source/check hosts.

### Đọc inventory và nhập

- `GET /admin/proxies` → `proxies[]`, `settings`, `stats`. Đối chiếu từng entry, không chỉ `stats.healthy`: thống kê này có thể đếm entry `ok=true` nhưng disabled. `running=true` ở HTTP/SOCKS không chứng minh healthy.
- `POST /admin/proxies` single JSON:
  ```json
  {
    "name": "public-sync:<instance>:<short-id>",
    "server": "<canonical-public-proxy-url>",
    "username": "",
    "password": "",
    "verify": true
  }
  ```
  Đây là schema mô tả, placeholder không phải URL chạy được. Không gửi trường `healthy`, `status`, score hoặc timestamps tự bịa.
- Server nhận `http://`, `socks5://`, `socks5h://`, không nhận `https://` proxy hay SOCKS4. HTTP proxy dùng CONNECT tới HTTPS destination; không coi đó là TLS tới chính proxy.
- Batch `batch` là **chuỗi nhiều dòng** `URL` hoặc `name|URL`, không phải array. Batch trả partial `added_count/skipped_count/errors/added`; v1 ưu tiên single import ít entry để đơn giản reconciliation.
- Dedup native dựa normalized server + username, không phải tên/password. Trùng proxy có sẵn: skip, không adopt/rename entry của người dùng.
- Add tạo entry **enabled trước khi verify**. Response `ok=true` chỉ nghĩa thao tác thêm, không chứng minh health. Native check có thể auto-disable proxy lỗi.
- Sau mỗi mutation, `GET /admin/proxies` đọc đúng `id`; chỉ nhận healthy khi entry enabled, `status.ok=true`, `quality_ok=true`, thời điểm kiểm tra mới và signals đạt policy đã duyệt. Geo/quality unknown không được nâng thành PASS. `muse_geo_ok=null` không được báo là đã qua kiểm tra Muse có xác thực.
- Native verify có GeoIP/Cloudflare trace/Muse reachability và có thể dùng cookie probe account disabled sẵn có cho `/access`. Không tự chạy generation để kiểm tra proxy. Nếu yêu cầu tuyệt đối không credential probe, API hiện tại chưa có opt-out: cần chốt thay đổi Muse riêng trước production.

### Test, disable và delete

- `POST /admin/proxies/{id}/test?auto_disable=true`: test/quarantine, có thể reconcile account.
- `PATCH /admin/proxies/{id}` chỉ có name/enabled; bật disabled→enabled mới ép test, gửi enabled=true lần nữa không phải force retest. Không dùng PATCH để thay server/password.
- `DELETE /admin/proxies/{id}?force=false&migrate_accounts=false`: bound/busy có thể409. `migrate_accounts=false` **không** đảm bảo account bất biến nếu force. V1 không force-delete, không batch-delete và không delete proxy đã gán.
- Không sửa trực tiếp `proxies.json`, SQLite/account/config. Native Muse sở hữu health/status/sweep/recovery; connector sở hữu discovery/provenance và chỉ lifecycle các entry thực sự do nó tạo.
- Route test/add await thread work, không trả job ID. Client timeout không hủy server write: chuyển UNKNOWN, đọc lại, không gửi POST lặp.

## 4. Quyết định phải duyệt: pool không hoàn toàn tách khỏi account

Source `app.py` tại `_verify_added_proxies`, `_summarize_proxy_tests` (khoảng9711–9808), sweep/recovery và `_restore_proxy_auto_disabled_accounts` cho thấy: thêm proxy verify thành công có thể tự khôi phục và gán account từng bị proxy-auto-disabled; sweep có thể migrate/disable account. Entry status chưa biết cũng có thể được selector xem xét. Không gọi auto-assign chưa đủ để nói “không account nào thay đổi”.

**Đề xuất ít thay đổi nhất (A):** giữ native pool semantics, connector không chủ động sửa/gán account; Andy chấp nhận side effects của pool, bao gồm native credential probe khi code chọn được account. Không sửa Muse chỉ để tạo connector. Phải nói rõ đây không phải strict inventory-only.

**Nếu Andy yêu cầu strict inventory-only (B):** trước production sync phải có thay đổi backend nhỏ, ví dụ persisted `auto_assign_eligible=false` ngay lúc create; mọi selector/restore/fallback/auto-import phải tôn trọng nó, entry cũ default tương thích. Rà toàn bộ đường chọn account/proxy và test, không chỉ bỏ endpoint auto-assign. Nếu cấm credential probe, cần opt-out tương ứng. Đây là thay đổi riêng của Muse, chưa được thực hiện hoặc coi là đã phê duyệt.

Không chọn ngầm A/B. Dry-run không ghi vẫn có thể phát triển sau khi owner duyệt phạm vi; production writes bị chặn đến khi chốt policy. Snapshot idle chỉ giảm race, không phải atomic admission; nếu cần bảo đảm tuyệt đối không đổi khi job bắt đầu đồng thời, cần native server guard/lock riêng.

## 5. Thiết kế Rust tối thiểu

Luồng một run:
1. Lấy instance lock, validate config và state; kiểm tra deadline. State hỏng/mất không tự nhận quyền quản lý entry cũ.
2. Tải tối đa vài HTTPS source allowlist; bounded body/time, redirect off; lỗi nguồn không coi là proxy chết.
3. Parse/dedup candidate public IP:port đúng protocol; loại CIDR trước khi upstream mở rộng, local files, credentials, path/query/fragment, hostname và mọi private/loopback/link-local/CGNAT/multicast/reserved/documentation range. IP validation có runnable negative tests.
4. Check HTTPS cố định qua explicit candidate, TLS/hostname verify bắt buộc, response đúng schema/exit IP hợp lệ, bounded body và latency. Không chỉ nhận200. Source DNS/IP phải được validate và kết nối pin để tránh rebinding/SSRF; Admin loopback là ngoại lệ đích cố định, không lấy từ danh sách.
5. Theo dõi freshness và success streak qua nhiều run; không đọc nhầm JSON output run trước. Upstream hiện giữ file cũ khi zero results và có source failures chỉ warning: cần sửa boundary này trước sync.
6. Login riêng, đọc ready/preflight/worker health và inventory; busy hoặc thiếu/không xác minh được health → skip writes. Không coi `rust_active_tasks=0` một mình là proof, vì default fallback có thể che worker health lỗi.
7. Tính diff, chỉ nhập tối đa số ít proxy qua API verify=true; exact readback; không đổi settings/account. Candidate không qua native admission không được tính healthy.
8. Owned unbound entries được đánh dấu stale sau nhiều lần lỗi; native sweep làm phần chính. Không re-enable manual-disable, không xóa proxy thủ công/bound, không xóa hàng loạt vì một run rỗng. Xóa owned unbound quá hạn chỉ sau policy/test được duyệt.
9. Atomic state write/replace đúng Windows, log summary nhỏ rồi thoát. Deadline trong write → pending/unknown, không giả rollback.

State JSON nhỏ, có schema version, instance ID, canonical URL, Muse ID, provenance, timestamps, streak và pending write intent. Prefix tên chỉ giúp đọc, không chứng minh ownership. Manual rename/disable/bind hoặc id/preimage khác → dừng quản lý target. Trước POST persist intent; timeout/response mất → readback. Do Muse không có idempotency key/owner metadata, concurrent writer tạo cùng endpoint có thể khiến origin ambiguous: không adopt/delete hoặc retry mù, dừng target để reconcile.

Reuse `tokio`, `reqwest`, `rustls` platform verifier, `serde_json`, `toml`, `url`, `ipnet` hiện hữu; giữ runtime current-thread và tắt TUI cho scheduled build. Không đổi allocator/PGO hay thêm database/framework trước khi đo. Cookie đơn có thể giữ bằng header của reqwest, không nhất thiết thêm cookie-jar crate. Không dùng RetryMiddleware upstream cho Admin mutations.

File dự kiến thay sau duyệt: `src/main.rs`, `src/raw_config.rs`, `src/config.rs`, `src/scraper.rs`, `src/http.rs`, `src/proxy.rs`, `src/output.rs` khi cần; thêm một `src/muse_sync.rs` chứa connector và unit tests. Chỉ thêm file khi thực tế cần; không tạo interface/factory cho một implementation. Giữ upstream history/MIT notices, pin version khi build, không auto-merge upstream vào production.

## 6. Budget đề xuất, chưa benchmark

- 3 source, tải đồng thời2, mỗi nguồn tối đa1MiB; tối đa500 candidate/run, check concurrency16 thay vì upstream512.
- Connect3s, check8s, tổng run180s; tối thiểu2 run thành công trước nhập, health local mới trong30phút trước write.
- Canary1 proxy mới/run, tối đa10 entry owned; không chạy native test-all mỗi run. API verify tốn nhiều request hơn local checker và phải được đo riêng.
- Lịch đề xuất60phút, `IgnoreNew`, không wake máy, không chạy bù dồn khi B offline, không auto-replay mutation UNKNOWN. Bootstrap2 run cách nhau15phút bằng thao tác có kiểm soát; lịch60phút phải recheck candidate trước admission.
- Source cache conditional HTTP/ETag nếu đơn giản; không tải GeoIP/ASN DB lớn mặc định. Country/score cuối dựa native Muse thay vì hai DB độc lập.
- Mục tiêu đo: working set dưới64MiB, state/log tổng dưới5MiB, không listener/idle process giữa run. Đây là mục tiêu nghiệm thu, **không phải số đã đo hoặc bảo đảm**. Nếu vượt: giảm sources/candidates/concurrency trước thêm hạ tầng.
- Checksum binary + pin source; một production + một rollback, bounded logs/cache, xóa staging/tests disposable sau nghiệm thu. Credentials, user data/profile không thuộc cleanup.

## 7. Roadmap theo kết quả

### P0 — Discovery và kế hoạch (hiện tại)
- [x] Tạo GitHub fork đúng lineage; pin upstream Rust và Muse stable.
- [x] Đọc schema/auth/import/health/lifecycle và account side effects; ghi phương án/tradeoff.
- [x] Không code connector, không live scrape, không production proxy write.
- [ ] Andy duyệt A/B, quyền Admin session/credential probe, giới hạn và lịch.
- Fork Actions tạm disable để không chạy matrix multi-platform/benchmark upstream khi chỉ push docs. Chưa có build/release/CI pass mới; bật CI tối thiểu là phạm vi triển khai sau duyệt.

### P1 — Rust dry-run an toàn
- Kết quả: một binary one-shot discovery/check có caps, freshness, cancellation, ownership state; không cần Admin credential/write.
- Checks dự kiến, chưa chạy: `cargo fmt --check`, `cargo check --locked`, `cargo test --locked`; Windows native test bằng fixture loopback riêng với policy exception chỉ trong test, không whitelist production private proxy.
- Test valid + malformed/private/reserved/CIDR/userinfo/redirect/TLS failure/body lớn/dedup/source outage/zero results/stale file/cancel/deadline. Không dùng public lists để thay unit fixtures.
- Đạt khi tất cả trust boundaries phủ test, dry-run không login/write, tài nguyên đo trong budget hoặc báo deviation.

### P2 — Sync trên Muse instance cô lập
- Kết quả: login/session, inventory diff, pending intent, single verify import/readback, ownership/lifecycle.
- Test401/403/429, sai Admin key, duplicate400, batch partial contract, committed POST mất response, state/crash boundaries, manual changes, busy/unknown no-write, concurrent duplicate/ambiguous no-adopt.
- So sánh account snapshots để bắt native side effects, không chỉ kiểm tra request log connector. Test A/B theo policy đã duyệt. Không dùng account/cookie production làm fixture.
- Đạt khi replay/rollback semantics rõ, không làm hỏng manual proxies, không retry mutation UNKNOWN. Không cần real generation.

### P3 — Canary B, chưa bật lịch
- Build native Windows x64 từ exact source/dependencies; verified artifact identity, không tự bypass SmartScreen/ExecutionPolicy.
- Provision credential riêng được duyệt; chạy một candidate được duyệt từ mạng B, native verify và API/UI readback.
- Run lại không duplicate; busy/unknown skip; manual proxy bất biến; bound proxy không bị xóa; stop/crash/restart không replay UNKNOWN.
- Đo thời gian, RAM peak, CPU time, traffic/request count và log/state; review quality/failure rate qua các run thực tế. Báo zero healthy đúng nếu không có.

### P4 — Lịch nhẹ và bàn giao
- Chỉ bật lịch sau canary đạt: task limited identity, IgnoreNew, deadline, không wake/catch-up flood.
- Existing Proxy Pool UI là nơi xem kết quả; summary lỗi gần nhất trong bounded local log, không thêm dashboard.
- Diễn tập stop schedule, phục hồi binary/state nhưng không overwrite account/DB; xóa owned unbound canary qua API khi retirement đã duyệt, verify readback.
- Nghiệm thu repo-first: exact revision/artifact, checks PASS/FAIL/NOT RUN, vận hành/secret provisioning/rollback/limits, không secrets. Dọn process/task/staging/cache của bài test; giữ app/tests + production/rollback tối thiểu.

## 8. Phụ thuộc, rủi ro và bước kế tiếp

- Public proxy là bên không tin cậy; TLS bảo vệ nội dung, không cung cấp SLA/anonymity hay chứng minh operator cho phép mọi cách dùng. Không tắt TLS/cài root của proxy. HTTPS endpoint allowlist không chứng minh mạng phía operator proxy.
- Không dùng country filter/IP rotation để né chính sách dịch vụ; native rejected region/block dừng admission, không vòng lặp tìm cách vượt gate.
- Proxy miễn phí thường chết nhanh, geo lạ hoặc bị Muse từ chối: chấp nhận zero healthy, không tự nâng concurrency/ngân sách hay dùng dịch vụ trả phí.
- API Admin quyền rộng và native account/credential side effects là quyết định trọng yếu. Strict mode cần sửa Muse riêng; không lén triển khai dưới tên connector.
- Native API thiếu owner tag/idempotency/CAS và atomic idle lease: dùng conservative reconciliation; không hứa exactly-once hoặc account bất biến từ polling.
- B offline không ảnh hưởng VPS điều phối; scheduler không tự mở public ingress, sửa Tailscale/Hermes/model hoặc dồn job khi reconnect.

**Bước tiếp theo duy nhất:** Andy đọc và duyệt/chỉnh kế hoạch này. Không bắt đầu P1–P4 trước duyệt. Thay đổi đáng kể về account behavior, credential scope, chi phí hoặc kiến trúc phải quay lại quyết định của Andy.
