# 🛡️ Linux CyberVault

실시간 파일 변경 감지, 종단간 암호화 및 무결성 검증, 안전 복구를 통합한 Linux 원격 백업 시스템  
ELEC462 System Programming Team Project (Team 1)

---

## 📌 1. Project Overview

Linux CyberVault는 사용자 실수, 시스템 오류, 비인가 데이터 변조로 인한 파일 손실을 방지하기 위해 개발한 Client–Server 구조의 실시간 자동 백업 및 복구 시스템입니다.

- ⚡ **실시간 자동 백업:** 지정된 디렉터리의 파일 생성·수정·삭제 이벤트를 실시간으로 감지하고, 백업 대상 파일을 원격 서버에 자동 전송
- 🔒 **종단간 암호화 및 무결성 검증:** AES-256-GCM 암호화와 SHA-256 해시 검증을 결합하여 저장·전송 과정의 데이터 위변조 차단
- 🔄 **안전한 버전별 복구:** 서버에 버전별로 보관된 백업 이력을 조회하고, 무결성 검증을 통과한 경우에만 기존 로컬 파일을 덮어쓰지 않고 안전하게 복원

---

## ✨ 2. Key Features

### 🖥️ Client (`client_app`)
1. **실시간 파일 모니터링 (`inotify`)**
   - `inotify_init`, `inotify_add_watch`, `poll`을 활용해 감시 디렉터리 내 파일 변경 이벤트를 실시간 감지
   - 특정 의심 확장자 감지 시 자동 백업을 중지하여 오염된 파일의 백업 유입 방지

2. **이벤트 큐 및 멀티스레드 비동기 처리 (`pthread`)**
   - 연속 발생하는 파일 이벤트를 작업 큐에 적재하고 워커 스레드에서 처리
   - `pthread_mutex`와 `pthread_cond`를 사용한 스레드 간 동기화

3. **종단간 암호화·무결성 검증 및 안전 복구 (`OpenSSL`)**
   - 권한(`0600`) 검증된 대칭키와 매 암호화마다 새로 생성하는 랜덤 IV 기반 AES-256-GCM 암호화 및 SHA-256 해시 생성
   - 임시 디렉터리(`mkdtemp`)에서 복호화·인증 태그·해시 검증을 완료한 뒤, 하드링크(`link`)를 이용해 기존 파일 덮어쓰기를 방지하며 안전하게 복원
   - 실행 중 네트워크 연결이 끊어질 경우 자동 재연결 및 서버 저장 위치부터 이어 보내기 지원

### 🗄️ Server (`server_app`)
1. **멀티스레드 동시 접속 및 공통 프로토콜 처리**
   - TCP 소켓(`socket`, `bind`, `listen`, `accept`)과 독립 워커 스레드(`pthread_detach`)를 통한 다중 클라이언트 병렬 처리
   - 명령어, 파일명, 데이터 크기 등을 규격화한 공통 바이너리 프로토콜 해석 및 경로 탐색(`..`, `/`) 차단

2. **버전별 원자적(Atomic) 백업 저장**
   - 동일 파일의 수정 이력을 순차 버전으로 구분하여 관리
   - 임시 파일 기록 후 `fsync` 디스크 동기화 및 `rename` 원자적 교체를 통해 불완전한 파일 저장 방지

3. **백업 목록 조회 및 버전별 스트리밍 전송**
   - 저장된 백업 파일 및 버전 목록 조회 기능 제공
   - 클라이언트가 요청한 특정 버전의 암호화 패키지를 청크 단위로 무손실 전송

---

## ⚙️ 3. System Architecture & Tech Stack

- **Language:** C (C11)
- **Environment:** Linux (Ubuntu)
- **Core System Calls & APIs (28종):**
  - File Monitoring: `inotify_init`, `inotify_add_watch`, `poll`
  - Concurrency & Sync: `pthread_create`, `pthread_detach`, `pthread_mutex_lock`, `pthread_cond_wait`, `pthread_cond_signal`
  - Network: `socket`, `bind`, `listen`, `accept`, `connect`, `send`, `recv`, `setsockopt`
  - File I/O & Atomic Recovery: `open`, `read`, `write`, `fstat`, `fsync`, `rename`, `unlink`, `mkdir`, `opendir`, `readdir`, `mkdtemp`, `link`
- **Cryptography:** OpenSSL EVP (`AES-256-GCM`, `SHA-256`, `OPENSSL_cleanse`)
- **Codebase Scale:** C 소스 파일 21개, 헤더 파일 11개 (순수 코드 약 1,940줄 / 헤더 포함 약 2,099줄)

---

## 📂 4. Directory Structure

```text
Team-1---System-Programming-Project/
├── Makefile          # client_app 및 server_app 빌드 설정
├── README.md
├── client/           # 실시간 모니터링, 암호화/복호화, 무결성 검증, 안전 복구 및 CLI 모듈
├── common/           # 공통 네트워크 프로토콜, 작업 큐, 로거 및 유틸리티 모듈
├── server/           # 멀티스레드 TCP 백업 서버 및 버전 관리 모듈
└── tests/            # 단위 및 통합 테스트 코드
```

---

## 🚀 5. Build & Usage

### Prerequisites
- GCC (`gcc`) & Make (`make`)
- OpenSSL Development Library (`libssl-dev`)

```bash
sudo apt-get update
sudo apt-get install -y build-essential libssl-dev
```

### Build
```bash
make
```
빌드가 완료되면 최상위 경로에 `client_app`과 `server_app` 실행 파일이 생성됩니다.

### Run Server
```bash
./server_app <PORT> <BACKUP_STORAGE_DIR>
# 예시: ./server_app 9000 ./server_storage
```

### Run Client
```bash
# 1. 실시간 디렉터리 감시 및 자동 백업 실행
./client_app watch <SERVER_IP> <PORT> <WATCH_DIR>

# 2. 서버에 저장된 백업 파일 및 버전 목록 조회
./client_app list <SERVER_IP> <PORT>

# 3. 특정 버전 백업 파일 안전 복구
./client_app restore <SERVER_IP> <PORT> <FILENAME> <VERSION> <OUTPUT_PATH>
```

---

## 👥 6. Team Collaboration

| 팀원 | 담당 영역 | 주요 구현 내용 |
| :--- | :--- | :--- |
| 김주희 | Server & Network | TCP 소켓 기반 통신, 멀티스레드 서버 아키텍처, 버전별 원자적 백업 저장 및 스트리밍 |
| 김하경 | Security & Recovery | SHA-256 무결성 검증, AES-256-GCM 암·복호화, 임시 공간 검증 기반 안전 복구 |
| 정지우 | Client & Common Core | 공통 바이너리 프로토콜, `inotify` 실시간 파일 감시, 작업 큐 기반 멀티스레드 처리, CLI |