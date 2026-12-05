<div align="center">

<a href="https://meomulgyeong-frontend-one.vercel.app">
  <img src="https://raw.githubusercontent.com/meomul-kyung/.github/main/profile/assets/logo.svg" width="96" alt="머물;경 로고"/>
</a>

# 머물;경(慶)

**여행이 머무는 곳, 경북의 새로운 발견**

경상북도 인구감소지역 15곳을 위한 체류형 여행 추천 서비스

### [🌏 머물;경 둘러보기 →](https://meomulgyeong-frontend-one.vercel.app)

<sub>2026 관광데이터 활용 공모전 웹·앱 개발 부문 출품작 · Team 모을경</sub>

</div>

<br/>

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/meomul-kyung/.github/main/profile/assets/screen-home.jpg" width="150" alt="홈"/></td>
    <td align="center"><img src="https://raw.githubusercontent.com/meomul-kyung/.github/main/profile/assets/screen-recommend.jpg" width="150" alt="지역 추천"/></td>
    <td align="center"><img src="https://raw.githubusercontent.com/meomul-kyung/.github/main/profile/assets/screen-itinerary.jpg" width="150" alt="여행 일정"/></td>
    <td align="center"><img src="https://raw.githubusercontent.com/meomul-kyung/.github/main/profile/assets/screen-region.jpg" width="150" alt="지역 상세"/></td>
    <td align="center"><img src="https://raw.githubusercontent.com/meomul-kyung/.github/main/profile/assets/screen-mypage.jpg" width="150" alt="마이페이지"/></td>
  </tr>
  <tr>
    <td align="center"><sub>홈</sub></td>
    <td align="center"><sub>지역 추천</sub></td>
    <td align="center"><sub>여행 일정</sub></td>
    <td align="center"><sub>지역 상세</sub></td>
    <td align="center"><sub>마이페이지</sub></td>
  </tr>
</table>

<br/>

## ✍️ 프로젝트 개요

| 항목 | 내용 |
|---|---|
| **공모전** | 2026 관광데이터 활용 공모전 (웹·앱 개발 부문) |
| **개발 기간** | 2026.07 ~ 2026.09 |
| **대상 지역** | 행정안전부 지정 경북 인구감소지역 15곳 — 고령·문경·봉화·상주·성주·안동·영덕·영양·영주·영천·울릉·울진·의성·청도·청송 |
| **한 줄 소개** | 취향에 맞는 지역을 추천하고, 머무는 일정을 만들어 주고, 여행이 지역에 남긴 기여를 공공 기준으로 보여주는 서비스 |

<br/>

## 💡 기획 배경

전국 89개 인구감소지역 중 15곳이 경상북도에 있습니다. 안동 하회마을, 문경새재, 울진 바다처럼 관광 자원은 충분하지만, 여행은 일부 유명 도시와 당일치기에 몰려 체류와 소비로 이어지지 못하고 있습니다.

「인구감소지역 지원 특별법」은 주민등록지가 아닌 지역에서 **하루 3시간 이상 머무는 사람**을 생활인구로 셉니다. 지역에 필요한 것은 더 많은 방문객이 아니라 **더 오래 머무는 방문객**이라는 점에서 출발했습니다.

| 문제 | 머물;경의 접근 |
|---|---|
| 당일치기로 한두 곳만 보고 떠남 | 하루 단위로 관광·식사·휴식을 배치한 **체류형 일정** 자동 생성 |
| 기존 플랫폼은 인기 지역 위주로 추천 | 추천 범위를 **경북 인구감소지역 15곳**으로 한정 |
| 운영시간·휴무일 정보가 부정확해 헛걸음 | 방문 요일과 대조한 **휴무 가능성 경고**, 조회 실패 시 임의 값 대신 빈칸으로 안내 |
| 여행이 지역에 어떤 도움이 됐는지 알 수 없음 | 여행 후 **생활인구 산입일수·지역 소비액** 산출 |

<br/>

## 📌 주요 기능

### 1. 조건 기반 지역 추천
- 여행 취향(9종 중 최대 3개) · 동행 형태(혼자·연인·친구·가족) · 여행 기간을 고르면 **상위 3개 지역**을 추천 사유와 함께 제공
- 지역별 태그 점수에, 한국관광공사 **관광 수요 강도** 데이터로 계산한 체류 기간 적합도를 더해 순위 산출 → 숙박일수에 따라 추천 지역이 달라짐
- 추천 없이 태그 필터로 15개 지역을 직접 둘러보기도 가능

### 2. 체류형 여행 일정 자동 생성
- TourAPI로 장소를 조회해 **하루 관광 3곳 + 식당 2곳**의 Day별 일정을 자동 생성
- 여행 기간에 열리는 **축제·행사를 해당 일자에 자동 삽입**
- 장소 개별 교체, 전체 재생성(이전 추천 장소 제외), 통신이 불안정한 현장을 위한 **PDF 저장·인쇄**

### 3. 이동 정보 · 운영시간 · 날씨
- 구간별 **자차·대중교통 소요시간과 요금 비교**, 요금 0원 구간은 무료버스 배지 표시
- 15개 시·군 공식 버스 시간표 연결, 카카오맵·네이버지도 길찾기 링크
- 방문 요일이 휴무일과 겹치면 **경고 배지**와 함께 바로 다른 장소로 교체
- 기상청 단기·중기예보를 이어 여행일 기준 최대 10일 날씨 제공

### 4. 지역 스토리
- 지역 정체성 문구와 **현지인 꿀정보**로 "왜 이 지역에 머물러야 하는가"를 먼저 설명

### 5. 여행 결과 기반 지역 기여도
- 여행 완료 후 체류 일자·인원·사용 금액을 입력하면 **방문 지역 수 · 누적 체류시간 · 지역 소비 · 생활인구 산입일수**를 산출
  - 생활인구 산입: 특별법 기준 그대로, 3시간 이상 머문 날만 1일로 계산
  - 예상 소비액: 2025 국민여행조사 기준 1인 1일 66,000원 적용
- 마이페이지에서 15개 지역 **스탬프**, 저장한 일정, 완료한 여행 기록 관리

<br/>

## ✨ 차별점

- **출처가 분명한 정보** — 실시간 API 응답에 출처와 조회 시각을 표기하고, 실패하면 추정 값으로 채우지 않음
- **실측 데이터 기반 추천** — 지역별 권장 체류일수를 고정값이 아닌 관광 수요 강도 지표로 산출
- **공공 기준에 근거한 기여도** — 서비스 자체 점수가 아니라 특별법과 국민여행조사 통계를 그대로 적용

<br/>

## 🏗️ 시스템 구성

```mermaid
flowchart LR
    U[사용자<br/>모바일 웹] --> F[Frontend<br/>React · Vercel]
    F -->|REST API| B[Backend<br/>Spring Boot · Docker]
    B --> DB[(MySQL)]
    B --> T[한국관광공사<br/>TourAPI · 관광 수요 강도]
    B --> W[기상청<br/>단기·중기예보]
    B --> K[카카오<br/>모빌리티·지도]
    B --> O[카카오·구글·네이버<br/>OAuth 2.0]
```

<br/>

## 📊 활용 데이터

| 데이터 | 활용 |
|---|---|
| **한국관광공사 국문 관광정보 서비스** | 지역별 장소·축제 조회, 운영시간·휴무일, 대표 사진 — 일정 생성의 핵심 데이터 |
| **한국관광공사 지역별 관광 수요 강도** | 숙박일수별 체류 강도로 지역 추천 점수 보정 |
| 기상청 단기예보 · 중기예보 | 여행 기간 날씨 |
| 카카오모빌리티 길찾기 · 카카오맵 대중교통 | 구간별 경로, 소요시간, 요금, 환승 |
| 행정안전부 인구감소지역 지정 현황 | 추천 대상 지역 기준 |
| 지자체 공식 버스 시간표 | 15개 시·군 대중교통 안내 |
| 카카오 · 네이버 · 구글 OAuth 2.0 | 소셜 로그인 |

<br/>

## ⚙️ 기술 스택

| 분류 | 기술 |
|---|---|
| **Frontend** | <img src="https://img.shields.io/badge/React_19-61DAFB?style=flat&logo=react&logoColor=black"/> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white"/> <img src="https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white"/> <img src="https://img.shields.io/badge/React_Router-CA4245?style=flat&logo=reactrouter&logoColor=white"/> <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white"/> |
| **Backend** | <img src="https://img.shields.io/badge/Java_21-007396?style=flat&logo=openjdk&logoColor=white"/> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white"/> <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=flat&logo=springsecurity&logoColor=white"/> <img src="https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat&logo=spring&logoColor=white"/> <img src="https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white"/> <img src="https://img.shields.io/badge/Gradle-02303A?style=flat&logo=gradle&logoColor=white"/> |
| **Database** | <img src="https://img.shields.io/badge/MySQL_8-4479A1?style=flat&logo=mysql&logoColor=white"/> |
| **Infra** | <img src="https://img.shields.io/badge/AWS_EC2-FF9900?style=flat&logo=amazonec2&logoColor=white"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white"/> <img src="https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white"/> <img src="https://img.shields.io/badge/Let's_Encrypt-003A70?style=flat&logo=letsencrypt&logoColor=white"/> <img src="https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white"/> |
| **Collaboration** | <img src="https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white"/> <img src="https://img.shields.io/badge/Notion-000000?style=flat&logo=notion&logoColor=white"/> |

<br/>

## 🧑‍💻 팀원

<table align="center">
  <tr>
    <td align="center" width="220">
      <a href="https://github.com/jaeiling"><img src="https://github.com/jaeiling.png?size=120" width="100" alt="jaeiling"/></a><br/>
      <b>안재일</b><br/>
      <sub>Backend · <a href="https://github.com/jaeiling">@jaeiling</a></sub>
    </td>
    <td align="center" width="220">
      <a href="https://github.com/Tsunami1030"><img src="https://github.com/Tsunami1030.png?size=120" width="100" alt="Tsunami1030"/></a><br/>
      <b>박혜일</b><br/>
      <sub>Backend · <a href="https://github.com/Tsunami1030">@Tsunami1030</a></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="220">
      <a href="https://github.com/grbuguj"><img src="https://github.com/grbuguj.png?size=120" width="100" alt="grbuguj"/></a><br/>
      <b>김재웅</b><br/>
      <sub>Frontend · <a href="https://github.com/grbuguj">@grbuguj</a></sub>
    </td>
    <td align="center" width="220">
      <a href="https://github.com/kim-onyu"><img src="https://github.com/kim-onyu.png?size=120" width="100" alt="kim-onyu"/></a><br/>
      <b>김온유</b><br/>
      <sub>Frontend · <a href="https://github.com/kim-onyu">@kim-onyu</a></sub>
    </td>
  </tr>
</table>

<br/>

## 📂 저장소

| 저장소 | 설명 |
|---|---|
| [**back**](https://github.com/meomul-kyung/back) | Spring Boot 백엔드 — 지역 추천, 일정 생성, 외부 API 연동, 기여도 산출 |
| [**front**](https://github.com/meomul-kyung/front) | React 프론트엔드 — 모바일 웹 화면 |

<br/>

---

<div align="center">
<sub>관광 정보 출처: ⓒ한국관광공사 · 날씨 정보 출처: 기상청</sub>
</div>
