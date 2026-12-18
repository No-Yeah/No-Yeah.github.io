# No-Yeah | Engineering Portfolio

**Infrastructure · System Operations · Security · Automation**

[기술 포트폴리오 바로가기](https://no-yeah.github.io/) · [Velog](https://velog.io/@mimic1995)

## 주요 기술 사례

| 분야 | 사례 |
|---|---|
| 인프라 | [R1Soft CDP 기반 물리 서버 10대 P2V 전환](https://no-yeah.github.io/#article/p2v) |
| 보안 | [Coraza WAF 및 로그 대시보드](https://no-yeah.github.io/#article/waf) |
| 자동화 | [Ansible 중앙관리 WEB UI](https://no-yeah.github.io/#article/ansible) |
| AI 활용 | [Proxmox 운영 리포트](https://no-yeah.github.io/#article/report) |

## 기술 기록 (Technical Archive)

Projects | 설계 및 구축 · Operations | 운영 및 문제 해결 · Lab | 테스트 및 검증 · Insights | 기술 분석 및 동향

Velog 기술 기록을 선별하고 실제 구현 범위에 맞춰 재작성한 기술 아카이브입니다.

## 버전 (Version)

v1.5.0 · [변경 이력](CHANGELOG.md) · [콘텐츠 운영 정책](EDITORIAL_POLICY.md)

8개 공개 사례의 수행 범위를 작성자에게 확인했습니다. 원문 전체 대조 및 이미지 검수는 별도 진행 대상입니다.

## ISMS-P 인프라 개선 경험 (작성자 확인)
- WEB/WAS 소스 설치 환경의 정기 버전 업그레이드(평균 연 1회 이상), OS 및 DB 업그레이드
- 데이터 마스킹 규칙 수립 및 개발팀 적용 요청
- 명세서·전자세금계산서 관련 서버 업그레이드 및 이중화 계획 수립
- DB 로그 기록 미흡 사항에 대한 개선 프로세스 수립 및 [MariaDB server_audit 구축](https://no-yeah.github.io/#article/audit)

위 항목은 작성자가 확인한 업무 범위이며 인증 취득 또는 이중화 구축 완료를 의미하지 않습니다. MariaDB 감사 로그 사례는 원문과 작성자 확인을 대조하여 발행했습니다. 나머지 개별 기술 문서는 별도 검수 대상입니다.

## AI Agent 기반 포트폴리오 운영 (AI-Assisted Portfolio Management)

본 사이트는 메인 기술 포트폴리오의 역할을 위해 별도로 운영하는 대내외 공개용 기술 아카이브입니다. Velog의 기술 기록은 제가 직접 작성하며, AI Agent와 스케줄링을 활용하여 신규 게시글을 주기적으로 확인하고 사전에 정의한 기준을 충족하는 글만 선별·정제합니다. 게시글 선정 기준, 문서 정제 규칙, 민감 정보 및 보안 검토 기준, 사실관계 검수 기준은 제가 직접 수립하고 관리합니다. AI Agent가 정제한 문서는 제가 최종 검토하고 배포를 승인한 후 공개합니다. 이러한 절차에도 불구하고 오류나 추가 설명이 필요한 내용이 있을 수 있으므로 기술 문의 및 정정 요청은 이메일로 전달해 주시면 확인하겠습니다.

[포트폴리오 운영 안내 및 기술 문의](https://no-yeah.github.io/#about)

## 보안 솔루션 운영

- FortiGate: IDC 및 사내 인터넷 방화벽 관리
- 오피스키퍼: DLP 운영 및 관리
- ESET: 백신 중앙관리

[기술별 경험](https://no-yeah.github.io/#matrix)

가상화 기술: XenServer, Proxmox.

## 추가 운영 및 검증 사례

- [FortiGate SSL-VPN 및 OTP 인증 관리 웹](https://no-yeah.github.io/#article/vpn): 기존 인증과 신규 OTP 인증을 병행하며 시범 운영 및 모니터링 중입니다.
- [RAID 백업 스토리지 서버 EOS 대응](https://no-yeah.github.io/#article/raid): 원격지 백업 스토리지의 OS를 CentOS 7에서 Rocky Linux 9로 교체했습니다.
- [Windows Server 2022 보안 업데이트 장애 대응](https://no-yeah.github.io/#article/winupdate): 매니지드 고객사 서버의 KB5034439 업데이트 오류에 대응했습니다.
- [IIS 웹 서버 유지보수 및 로그 관리](https://no-yeah.github.io/#article/iis): 매니지드 고객사 IIS 환경에서 로그 관리와 HTTPS 리다이렉션을 설정했습니다.
- [FortiGate 방화벽 정책 조회 도구](https://no-yeah.github.io/#article/fwsearch): Ansible WEB UI에 방화벽 정책 조회 기능을 추가하고 있습니다.
- [Tomcat 기반 Guacamole 원격접속 환경 검증](https://no-yeah.github.io/#article/guacamole): 운영 도입을 목적으로 원격접속 웹 환경을 구축해 테스트했습니다.
- [Suricata 및 ntopng 네트워크 탐지 운영](https://no-yeah.github.io/#article/ids): 서비스 환경에 네트워크 탐지 및 모니터링을 적용했습니다.
- [XenServer VM 복제 및 템플릿 관리](https://no-yeah.github.io/#article/xen): 실제 업무에서 VM 복제와 템플릿 관리를 수행했습니다.

- MSSQL 설치·운영·백업·장애 대응, 전용 DB 접근제어 솔루션 운영, 정보보호 공시 직접 참여 (제품명 및 세부 범위 미기재).
- Cisco ARP 조회, DCN 설정 백업·복원·복제, 라이선스 갱신 및 유지보수 업체 관리.
