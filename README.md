<p align="center"><sub>INFRASTRUCTURE ENGINEERING PROJECT</sub></p>

<h1 align="center">페일스톱</h1>
<p align="center">FAILSTOP</p>

<h3 align="center">고가용성 인프라 구축 및 AI 관제 시스템</h3>
<p align="center">Linux·AWS 기반 모의 거래소 인프라 설계 및 운영</p>
<p align="center"><strong>🏆 교내 프로젝트작품 경진대회 은상</strong></p>

<table align="center">
  <tr>
    <td align="center" width="230"><sub>HIGH AVAILABILITY</sub><br><strong>고가용성</strong></td>
    <td align="center" width="230"><sub>DISASTER RECOVERY</sub><br><strong>장애 복구</strong></td>
    <td align="center" width="230"><sub>AI MONITORING</sub><br><strong>AI 관제</strong></td>
  </tr>
</table>

<p align="center">
  <img src="https://img.shields.io/badge/Rocky_Linux_10-10B981?logo=rockylinux&logoColor=white" alt="Rocky Linux">
  <img src="https://img.shields.io/badge/Amazon_Linux_2023-232F3E?logo=linux&logoColor=white" alt="Amazon Linux 2023">
  <img src="https://img.shields.io/badge/AWS-FF9900?logo=amazonwebservices&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/VirtualBox-183A61?logo=virtualbox&logoColor=white" alt="VirtualBox">
  <img src="https://img.shields.io/badge/Packet_Tracer-1BA0D7?logo=cisco&logoColor=white" alt="Packet Tracer">
  <img src="https://img.shields.io/badge/pfSense-212121?logo=pfsense&logoColor=white" alt="pfSense">
  <img src="https://img.shields.io/badge/HAProxy-106DA9" alt="HAProxy">
  <img src="https://img.shields.io/badge/Suricata-EF6B1E" alt="Suricata">
  <br>
  <img src="https://img.shields.io/badge/PostgreSQL_17-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Patroni-2F6DB5" alt="Patroni">
  <img src="https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white" alt="Prometheus">
  <img src="https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white" alt="Grafana">
  <img src="https://img.shields.io/badge/k6-7D64FF?logo=k6&logoColor=white" alt="k6">
  <img src="https://img.shields.io/badge/Java_21-007396?logo=openjdk&logoColor=white" alt="Java 21">
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/MS_Teams-5059C9?logo=microsoftteams&logoColor=white" alt="MS Teams">
  <img src="https://img.shields.io/badge/DGX_Spark-76B900?logo=nvidia&logoColor=white" alt="DGX Spark">
</p>

<p align="center">이상혁 · 개인 프로젝트 · 2026.07 – 2026.10<br>한국폴리텍대학 광명융합기술교육원</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=NkxwUpjnh6Q"><strong>▶ 프로젝트 영상 보기</strong></a>
  &nbsp;·&nbsp; <a href="docs/portfolio/failstop-presentation.pdf">발표 자료 PDF</a>
</p>

제가 만든 모의 거래소를 AWS에 배포하고 두 가지 상황을 시험했습니다. 시세 조회가 몰릴 때는 조회 전용 서버를 추가했고, 주 DB의 전원을 끈 뒤에는 이미 접수한 주문이 새 주 DB에 남았는지 대조했습니다.

| 개인 AWS 시험 | 결과 |
| :--- | :--- |
| 조회 부하 | 관리 콘솔에서 증설을 승인한 뒤 [**67초**](증거본/2026-10-10_AWS_시연촬영/README.md) 만에 조회 서버가 로드밸런서에 합류 |
| 주 DB 전원 차단 | [**23.0초**](증거본/2026-10-10_개인AWS_DB장애시험/README.md) 뒤 예비 DB 승격. 장애 전 [**주문 196건 · 체결 129건**](증거본/2026-10-10_개인AWS_DB장애시험/raw2/new_primary_verify.txt) 전부 대조 일치 |

<table width="100%">
  <tr>
    <td width="50%" align="center">
      <a href="#인프라-운영"><img src="docs/portfolio/aws-overview.jpg" width="420" alt="거래 서버와 조회 전용 서버, 주 DB와 예비 DB를 연결한 AWS 구성도"></a>
    </td>
    <td width="50%" align="center">
      <a href="#거래소-개발"><img src="docs/portfolio/site-exchange.jpg" width="420" alt="페일스톱 모의 거래소의 시세와 주문 화면"></a>
    </td>
  </tr>
  <tr>
    <td align="center"><a href="#인프라-운영"><strong>인프라 운영</strong></a><br>Linux · AWS · 조회 증설과 DB 복구</td>
    <td align="center"><a href="#거래소-개발"><strong>거래소 개발</strong></a><br>Java · Spring Boot · 주문 접수와 체결</td>
  </tr>
</table>

## 인프라 운영

[전체 AWS 구성도](docs/portfolio/aws.jpg) · [개인 AWS 시험 영상 원본](발표덱/assets/video/failstop-aws-demo-v9.mp4)

### 조회 요청이 몰릴 때 어느 서버를 늘릴까?

거래 서버 두 대는 주문을 체결하면서 시세 조회에도 응답합니다. 시세를 보러 온 사람이 늘었다고 주문을 처리하는 노드까지 늘릴 필요는 없었습니다. 평소에는 거래 서버 두 대를 운영하고, 부하가 몰릴 때 조회 전용 서버 한 대를 켜도록 구성했습니다.

관제 서버는 CPU 경보를 Teams로 보냅니다. 온프레미스 AI는 앱과 DB 지표, 현재 서버 수, 최근 조치 기록을 보고 증설을 제안합니다. 저는 관리 콘솔에서 그 근거를 확인하고 실행을 승인했습니다.

| 시각 (KST) | 조회 부하 시험에서 일어난 일 |
| :--- | :--- |
| 03:02:12 | 앱 CPU 경보가 다시 울림 |
| 03:03:57 | 첫 판단이 출력 형식 오류로 실패한 뒤, AI가 조회 서버 한 대 추가를 제안 |
| 03:05:49 | 관리 콘솔에서 증설 승인 |
| 03:06:56 | 조회 서버가 로드밸런서에 합류 |

경보부터 합류까지 [**4분 44초**](증거본/2026-10-10_AWS_시연촬영/README.md)가 걸렸습니다. 이 중 승인 후 서버 기동과 로드밸런서 검사에 걸린 시간이 67초입니다.

<details>
<summary><b>관제 화면과 조치 권한 보기</b></summary>

![서버 상태와 AI 운영 모드를 확인하는 관제센터](docs/portfolio/site-control.jpg)

[AI 조치 권한 설계](docs/reference/adr/0035-ai-operations-authority.md) · [조회 서버 조치 정책 코드](web/lib/admin/aiPolicy.ts)

</details>

---

### DB가 승격된 뒤에도 왜 주문을 기다렸을까?

접수가 끝난 주문을 지키려고 PostgreSQL에 엄격 동기 복제를 적용했습니다. 주 DB가 멈추면 Patroni가 예비 DB를 승격합니다. 새 주 DB는 쓰기 내용을 함께 기록할 동기 예비가 붙을 때까지 주문 쓰기를 기다립니다.

| 전원 차단 후 | 개인 AWS 전원 차단 시험 2회차 |
| :--- | :--- |
| **23.0초** | 예비 DB가 새 주 DB로 승격 |
| 약 28초 | 시험 도구가 옛 주 DB의 전원을 다시 켬 |
| **70.1초** | 옛 주 DB가 동기 예비로 복귀한 뒤 새 주 DB에서 첫 주문 커밋 |

[전원 차단 시험 시각표](증거본/2026-10-10_개인AWS_DB장애시험/README.md) · [엄격 동기 복제를 선택한 이유](docs/reference/adr/0036-patroni-strict-sync-db-failover.md)

복구 후에는 장애 전에 기록해 둔 주문과 체결을 새 주 DB에서 다시 찾았습니다. [주문 196건과 체결 129건](증거본/2026-10-10_개인AWS_DB장애시험/raw2/new_primary_verify.txt)이 모두 남아 있었습니다. 이 수치는 시연 촬영과 별도로 진행한 전원 차단 시험에서 측정했습니다.

---

## 거래소 개발

가격과 수량을 입력하는 주문 화면, 주문을 받는 API, 조건이 맞는 주문을 체결하는 엔진을 만들었습니다. 시스템을 운영할 때는 시세를 읽는 요청과 거래 기록을 바꾸는 요청이 서로 다른 경로를 쓴다는 점이 중요했습니다. 조회 부하 시험에서는 전자만 별도 서버로 분산했습니다.

[거래소 화면 크게 보기](docs/portfolio/site-exchange.jpg) · [주문 API 코드](server/app/src/main/java/kr/exchange/api/order/OrderController.java) · [매칭 엔진 코드](server/engine/src/main/java/kr/exchange/engine/core/MatchingEngineImpl.java)

---

**수상**　2026.10.14 · 교내 전체 학과 대상 프로젝트작품 경진대회 은상
