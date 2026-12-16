<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1A2E,100:1F4E79&height=160&section=header&text=%EC%9C%84%ED%98%91%EC%9D%84%20%EB%B6%84%EC%84%9D%ED%95%98%EA%B3%A0%2C%20%EB%8C%80%EC%9D%91%20%EC%B2%B4%EA%B3%84%EB%A5%BC%20%EC%84%A4%EA%B3%84%ED%95%A9%EB%8B%88%EB%8B%A4.&fontSize=34&fontColor=FFFFFF&fontAlignY=38&desc=%EA%B9%80%EB%AF%BC%ED%98%81%20%7C%20Security%20Engineering&descSize=18&descAlignY=62&animation=fadeIn" width="100%" alt="위협을 분석하고, 대응 체계를 설계합니다. 김민혁 | Security Engineering"/>

<img src="https://readme-typing-svg.demolab.com?font=Noto+Sans+KR&weight=500&size=22&duration=3000&pause=1200&color=4FA3E0&center=true&vCenter=true&width=640&height=44&lines=%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC%20%EB%B3%B4%EC%95%88%20%C2%B7%20%EB%A1%9C%EA%B7%B8%20%EB%B6%84%EC%84%9D%20%C2%B7%20%ED%83%90%EC%A7%80%20%EB%A3%B0;%EC%9B%B9%20%EC%B7%A8%EC%95%BD%EC%A0%90%20%EC%A7%84%EB%8B%A8%20%C2%B7%20%EC%B7%A8%EC%95%BD%EC%A0%90%20%EA%B4%80%EB%A6%AC;AI%20%EB%B3%B4%EC%95%88%20%C2%B7%20LLM%20%EA%B3%B5%EA%B2%A9%C2%B7%EB%B0%A9%EC%96%B4%20%ED%85%8C%EC%8A%A4%ED%8A%B8%20%C2%B7%20DLP" alt="네트워크 보안 · 웹 취약점 진단 · AI 보안"/>

</div>

## About

- 컴퓨터공학을 전공했고, SK쉴더스 루키즈 과정에서 네트워크·웹·AI 보안 프로젝트를 진행했습니다.
- 방화벽·IPS·SIEM을 연동한 위협 탐지 환경, 웹 취약점 진단 도구, 사내 메신저 민감정보 유출 방지 시스템을 만들었습니다.
- 신규 취약점을 자산과 맞춰 알리는 봇을 만들고, 거기에 붙인 LLM 요약 기능을 직접 공격해 보며 방어를 검증했습니다.

<br>

## Projects

| 프로젝트 | 내용 | 역할 |
|---|---|---|
| **FIVE_EYES**<br><sub>2026.10 – 2026.12 · 5명</sub> | **네트워크 보안 · SIEM · 엔드포인트**<br>가상 공항 업무 포털을 대상으로 공격 시험 → 방화벽(pfSense) → IPS(Suricata) → SIEM(Splunk) → SOC 대시보드로 이어지는 위협 탐지·대응 체계 구축. 웹 요청 위험도를 판정하는 AI 모델과 CrowdStrike Falcon 단말 탐지를 연동<br><sub>[SOC 대시보드](https://github.com/MinHyeok39/FIVE_EYES-Dashboard) · [AI 위험도 판정 모델](https://github.com/MinHyeok39/FIVE_EYES-AI-Model)</sub> | 팀장<br>메인 서버 구축, 인프라 통합, SOC 대시보드, AI 위험도 판정 모델 |
| **[vuln-radar](https://github.com/MinHyeok39/vuln-radar)**<br><sub>2026.12 · 개인</sub> | **취약점 관리 · LLM 보안**<br>CISA KEV·NVD·EPSS에서 신규 취약점을 수집해 자산 버전과 맞추고, 우선순위를 매겨 슬랙으로 알리는 봇. LLM 요약 기능을 promptfoo로 공격해 OWASP LLM Top 10 기반 공격 28건의 성공률을 68%에서 0%로 낮춤<br><sub>[대시보드](https://minhyeok39.github.io/vuln-radar/)</sub> | 개인 프로젝트<br>설계·개발 전체 |
| **[AI_Scanner](https://github.com/MinHyeok39/AI_Scanner)**<br><sub>2026.08 · REDRED</sub> | **웹 취약점 진단**<br>웹 취약점 후보를 찾고 담당자 검토를 거쳐 진단 보고서와 시큐어코딩 가이드를 만드는 도구 | 팀장<br>AI Scanner 개발, 대시보드 연동 |
| **[ShieldChat](https://github.com/MinHyeok39/ShieldChat)**<br><sub>2026.07 · 8명</sub> | **DLP · AI 보안**<br>사내 메신저 민감정보 유출 방지. 규칙, ML/DL, LLM 순서로 판단하는 계층형 탐지 | ML/DL/LLM 파트<br>1차 탐지 규칙 필터 설계·개선 |
| **[ai-smart-alarm](https://github.com/MinHyeok39/ai-smart-alarm)**<br><sub>2025.09 – 2025.11 · 3명</sub> | **모바일 앱 · ML**<br>수면 기록으로 알람 강도를 예측하는 Flutter 앱 (FastAPI, LightGBM·LSTM) | 팀장<br>Firebase 연결, Firestore 저장 코드 초기 구현 |

<br>

## Tech Stack

| 구분 | 기술 |
|---|---|
| 보안 | <img src="https://img.shields.io/badge/pfSense-212121?style=flat-square&logo=pfsense&logoColor=white" alt="pfSense"/> <img src="https://img.shields.io/badge/Suricata-EF8B22?style=flat-square" alt="Suricata"/> <img src="https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white" alt="Splunk"/> <img src="https://img.shields.io/badge/CrowdStrike_Falcon-E01F3D?style=flat-square" alt="CrowdStrike Falcon"/> <img src="https://img.shields.io/badge/Kali_Linux-268BEE?style=flat-square&logo=kalilinux&logoColor=white" alt="Kali Linux"/> <img src="https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white" alt="Burp Suite"/> <img src="https://img.shields.io/badge/promptfoo-5A45FF?style=flat-square" alt="promptfoo"/> |
| AI | <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn"/> <img src="https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI API"/> <img src="https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini API"/> |
| 개발 | <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/> |
| 환경 | <img src="https://img.shields.io/badge/VMware-607078?style=flat-square&logo=vmware&logoColor=white" alt="VMware"/> <img src="https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu"/> <img src="https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white" alt="Tailscale"/> |

<br>

## Blog

<a href="https://velog.io/@mh_security"><img src="https://img.shields.io/badge/Velog-20C997?style=flat-square&logo=velog&logoColor=white" alt="Velog"/></a>

<a href="https://velog.io/@mh_security"><img src="https://velog-github-badge.vercel.app/badge/mh_security?theme=light&posts=3" alt="velog 최근 글"/></a>

<br>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F4E79,100:0B1A2E&height=90&section=footer" width="100%" alt=""/>

</div>
