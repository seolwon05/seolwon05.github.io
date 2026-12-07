---
title: "[논문 리뷰] Phishing Attacks against Password Manager Browser Extensions(USENIX Security 2025)"
date: 2026-12-07 14:00:00 +0900
description: "비밀번호 관리자 브라우저 확장 프로그램 피싱에 대해 알아보기"
# thumbnail: "/assets/img/posts/대표-이미지.jpg"
categories:
  - "Research & Conference"
tags: [research, paper-review, phishing, password-manager]
---

# 서론

<br>

비밀번호 관리자가 피싱을 막는 데 어떻게 도움이 되는지, 비밀번호 관리자 자체를 노리는 피싱에는 어떤 한계가 있는지 알아보고 정리해보았습니다.

<br>

## 논문 요약
비밀번호 관리자는 저장된 비밀번호를 해당 사이트에서만 자동 완성하기 때문에 가짜 사이트를 알아차리는 단서가 될 수 있다. 하지만 이 논문은 **가짜 사이트가 비밀번호 관리자 확장 프로그램의 잠금 해제 화면을 흉내 낼 때** 사용자가 어떻게 행동하는지 살펴본다.

<br>

<aside class="case-callout" markdown="1">

<p class="case-callout-title">목차</p>

1. 논문 정보와 선정 이유
2. 배경: 브라우저 화면과 비밀번호 관리자
3. 공격의 핵심 아이디어
4. 실험 방법과 결과
5. 연구의 한계
6. 느낀 점

</aside>

<br>

## 1. 논문 정보와 선정 이유

| 항목 | 내용 |
| --- | --- |
| 제목 | *Phishing Attacks against Password Manager Browser Extensions* |
| 저자 | Claudio Anliker, Daniele Lain, Srdjan Čapkun |
| 학회 | USENIX Security Symposium 2025 |
| 주제 | 피싱, 비밀번호 관리자, 브라우저 UI, 사용자 보안 |
| 원문 | [USENIX 공식 페이지](https://www.usenix.org/conference/usenixsecurity25/presentation/anliker) · [논문 PDF](https://www.usenix.org/system/files/usenixsecurity25-anliker.pdf) |

아직 관심 분야를 정하지 못해 일상에서 직접 마주치는 보안 문제부터 읽어보려고 이 논문을 골랐다. 로그인할 때 비밀번호 관리자를 쓰는 경험은 익숙하지만, 웹페이지가 확장 프로그램의 화면처럼 보이는 것을 만들어 낼 수 있다는 점은 생각해 본 적이 없었다.

읽기 전에는 **"비밀번호 관리자가 설치되어 있으면 가짜 사이트에서는 비밀번호 입력을 막아 주지 않을까?"**라고 예상했다. 논문을 읽고 나니 ‘웹사이트 비밀번호 자동 완성’과 ‘비밀번호 관리자 자체의 마스터 비밀번호 입력’은 다른 문제였다.

<br>

## 2. 배경: 브라우저 화면과 비밀번호 관리자

<br>

### 2-1. 비밀번호 관리자는 무엇을 하는가?

**Password Manager(PM, 비밀번호 관리자)**는 사이트별 비밀번호를 저장하고 로그인할 때 입력을 돕는 도구다. 여러 비밀번호를 보관하는 저장소를 열기 위해 **마스터 비밀번호**를 사용하는 제품도 있다. 이 논문에서 다루는 것은 브라우저에 설치하는 확장 프로그램 형태의 비밀번호 관리자다.

예를 들어 가짜 로그인 사이트에 들어갔을 때, 비밀번호 관리자가 원래 사이트의 비밀번호를 자동 완성하지 않는다면 주소를 다시 확인할 계기가 된다. 그러나 사용자가 비밀번호 관리자 **자체**의 잠금 해제 화면이라고 믿고 마스터 비밀번호를 입력한다면 이야기가 달라진다.

<br>

### 2-2. 브라우저 화면은 누가 그리는가?

브라우저의 주소창과 확장 프로그램 아이콘이 있는 윗부분은 브라우저가 관리한다. 반면 그 아래 웹페이지 내용은 방문한 사이트가 그린다. 방문한 사이트가 마음대로 바꿀 수 있는 영역을 **뷰포트(viewport)**라고 한다.

비밀번호 관리자 확장 프로그램은 로그인 입력칸 주변에 아이콘을 표시하거나, 잠겨 있을 때 잠금 해제 화면을 보여준다. 사용자는 이 화면을 평소 비밀번호 관리자의 일부로 받아들일 수 있다. 하지만 아이콘이나 팝업처럼 보이는 모양이 웹페이지 영역에도 놓일 수 있다면, **모양만으로는 누가 그린 화면인지 판단하기 어렵다.**

<div class="post-image-pair">
  <figure>
    <img src="/assets/img/posts/password_manager_Explanation_1.png" alt="비밀번호 관리자 확장 프로그램의 브라우저 팝업" loading="lazy">
  </figure>
  <figure>
    <img src="/assets/img/posts/password_manager_Explanation_2.png" alt="로그인 입력칸에 표시된 비밀번호 관리자 아이콘" loading="lazy">
  </figure>
</div>
<p class="post-image-pair-caption">Figure 1: Common UI elements of password manager browser extensions</p>

Figure 1은 입력칸 주변 아이콘, 브라우저 확장 프로그램 팝업 등 사용자가 평소 보는 화면 요소를 보여준다. 이 모습을 먼저 알아야 뒤에서 어떤 부분을 흉내 냈는지 이해하기 쉽다.

<div class="post-image-pair">
  <figure>
    <img src="/assets/img/posts/password_manager_Explanation_3.png" alt="브라우저 팝업 페이지에 표시된 비밀번호 관리자 로그인 화면" loading="lazy">
    <figcaption>Figure 2-1: Password manager logins in a browser popup page and an application window</figcaption>
  </figure>
  <figure>
    <img src="/assets/img/posts/password_manager_Explanation_4.png" alt="별도 애플리케이션 창에 표시된 비밀번호 관리자 로그인 화면" loading="lazy">
    <figcaption>Figure 2-2: Password manager logins in a browser popup page and an application window</figcaption>
  </figure>
</div>

Figure 2는 잠금 해제 화면이 브라우저의 새 페이지나 별도 창으로 나타나는 경우다. 화면이 나타나는 위치가 제품마다 다르다는 점을 보여준다.

마스터 비밀번호는 여러 사이트의 비밀번호를 담은 저장소를 여는 데 쓰인다. 개별 사이트 비밀번호를 입력하는 상황보다 유출의 범위가 클 수 있으므로, 저자들은 이 입력을 공격 목표로 삼았다.

<br>

## 3. 공격의 핵심 아이디어

이 논문의 공격은 사용자를 비밀번호 관리자 홈페이지로 바로 데려가지 않는다. 먼저 사용자가 익숙한 서비스에 로그인해야 할 것처럼 만든다. 사용자가 저장된 비밀번호를 꺼내려는 시점에, 웹페이지 안에서 **잠긴 비밀번호 관리자 확장 프로그램처럼 보이는 화면**을 보여준다.

흐름을 단순화하면 다음과 같다.

1. 사용자가 로그인 안내를 받고 사이트에 접속한다.
2. 로그인 과정에서 비밀번호 관리자를 열려고 한다.
3. 사이트가 실제 확장 프로그램과 닮은 잠금 해제 화면을 보여준다.
4. 사용자가 이를 진짜 화면으로 믿으면 마스터 비밀번호를 입력한다.

이 공격에서 웹사이트는 실제 확장 프로그램의 화면을 제어하지 않는다. 사용자가 보는 페이지 안에 비슷한 화면을 표시한다. **비밀번호 관리자의 암호화가 깨진 것이 아니라, 화면의 출처를 혼동하게 만드는 피싱**이다. 논문은 Bitwarden, 1Password, LastPass, Dashlane을 대상으로 살펴봤다.

<figure class="post-figure">
  <img src="/assets/img/posts/password_manager_Explanation_5.png" alt="1Password의 가짜 팝업과 실제 팝업 비교" loading="lazy">
  <figcaption>Figure 3: Forged and real extension popups for 1Password</figcaption>
</figure>

Figure 3의 가짜 화면과 진짜 화면을 비교하면 차이가 아예 없는 것은 아니다. 가짜 화면에는 사용자 프로필 사진이 없고, 브라우저 윗부분과 겹치는 방식도 다르다. 그런데 실제 사용자가 이런 차이를 보고 입력을 멈추는지는 별도의 문제다.

<br>

## 4. 실험 방법과 결과

<br>

### 4-1. 실험 방법

연구진은 대학 구성원을 대상으로 피싱 모의 실험을 했다. 대학의 통합 로그인 화면을 닮은 페이지로 안내하고, 대상 확장 프로그램을 쓰는 방문자에게 비밀번호 관리자 화면을 모방한 UI를 보여줬다. 방문자가 어느 화면과 상호작용했는지 관찰하고, 이후 안내와 선택형 설문을 진행했다.

실험 규모를 읽을 때는 **서로 다른 분모**를 구분해야 한다.

| 단계 | 인원 | 의미 |
| --- | ---: | --- |
| 피싱 메일 수신 | 29,809명 | 실험 안내를 받은 전체 인원 |
| 피싱 페이지 방문 | 12,006명 | 링크를 열어 본 인원 |
| 지원되는 컴퓨터에서 방문 | 9,422명 | 분석 대상이 된 데스크톱·노트북 방문자 |
| 대상 비밀번호 관리자 감지 | 448명 | 네 가지 확장 프로그램 중 하나가 감지된 사용자 |
| 마스터 비밀번호 입력으로 판정 | 140명 | 아래의 31.25%를 계산한 분자 |

연구진은 실제 비밀번호 문자열을 저장하지 않았다. 입력 길이와 두 번 입력한 값의 유사도 같은 **메타데이터**로 로그인 시도를 판정했다. 따라서 아래 결과는 연구진의 판정 기준에 따른 수치다. 실험 뒤에는 참여자에게 모의 피싱이었다고 알렸다.

<br>

### 4-2. 결과: 31.25%는 무엇을 뜻할까?

대상 비밀번호 관리자 사용자 448명 중 140명이 모방 화면에 마스터 비밀번호를 입력한 것으로 판정됐다. **31.25%는 전체 메일 수신자 중 비율이 아니라, 확장 프로그램이 감지된 448명 중 비율**이다.

| 비밀번호 관리자 | 마스터 비밀번호 입력 판정 | 비율 |
| --- | ---: | ---: |
| Bitwarden | 55/219명 | 25.11% |
| 1Password | 62/138명 | 44.93% |
| LastPass | 3/57명 | 5.26% |
| Dashlane | 20/34명 | 58.82% |
| 전체 | **140/448명** | **31.25%** |

<figure class="post-figure">
  <img src="/assets/img/posts/password_manager_Explanation_6.png" alt="비밀번호 관리자별 피싱 실험 결과를 정리한 Table 2" loading="lazy">
  <figcaption>Table 2: Performance of participants that used a supported password manager</figcaption>
</figure>

Table 2에는 마스터 비밀번호를 입력한 경우와 대학 통합 로그인 비밀번호를 입력한 경우가 함께 나온다. 위의 표는 그중 마스터 비밀번호 입력 결과만 추려 정리한 것이다.

이 표만 보고 특정 제품이 본질적으로 더 안전하거나 위험하다고 결론 내리기는 어렵다. 집단 크기와 실험 화면, 평소 사용 습관이 달랐다. 특히 LastPass 이용자는 마스터 비밀번호보다 대학 로그인 비밀번호를 직접 입력하는 경우가 많았다. 연구진도 **로그인하려는 서비스의 선택**이 공격 성공률에 영향을 준다고 해석한다.

외형이 조금 달라도 안전하다고 볼 수는 없었다. 모방 UI에서 이상한 점을 언급한 설문 응답자 37명 중 27명은 마스터 비밀번호를 입력했다. 이상함을 *눈치챘는가*와 그 때문에 *입력을 멈췄는가*는 다른 문제라는 점이 인상적이었다.

<br>

## 5. 연구의 한계

실험은 한 대학에서 이뤄졌고 참여자도 학생 비중이 높았다. 모바일 환경은 대상에서 제외됐다. 실험에 사용한 로그인 페이지는 대학 통합 로그인 화면이었는데, 자주 쓰는 비밀번호라면 관리자를 열지 않고 직접 입력할 수 있다. 다른 서비스나 다른 사용자 집단에서도 같은 비율이 나올지는 알 수 없다.

또한 비밀번호를 저장하지 않고 입력 메타데이터로 판정했으므로 실제 마스터 비밀번호가 정확히 입력됐는지를 하나하나 검증한 결과는 아니다. **이 연구가 보여준 것은 네 가지 확장 프로그램의 UI를 모방했을 때 상당수 사용자가 입력을 시도했다는 사실**이다. 모든 비밀번호 관리자나 모든 피싱 상황의 성공률을 제시한 것은 아니다.

논문은 비밀번호 관리자 UI를 브라우저의 신뢰할 수 있는 영역과 더 명확히 분리하는 방안을 논의한다. 그러나 사용자가 화면 차이를 알아차리고도 입력했다는 결과를 보면, 단순히 색이나 위치를 바꾸는 것만으로 충분할지도 의문이다. 피싱에 강한 인증 방식도 검토할 수 있지만, 계정 복구 경로처럼 별도로 살펴야 할 부분이 남는다.

<br>

## 6. 느낀 점과 앞으로 할 것

처음에는 ‘비밀번호 관리자가 있으면 가짜 사이트에서 자동 완성이 안 되니 괜찮다’고 생각했다. 이 논문을 읽고 **자동 완성이 제공하는 보호와 사용자가 화면의 출처를 믿는 문제는 구분해야 한다**는 것을 배웠다. 보안 도구가 올바르게 동작해도 사용자가 도구를 여는 과정에서 다른 공격면이 생길 수 있다.

개인적으로 가장 흥미로운 부분은 UI가 조금 달라 보인다는 사실을 인지한 사람도 입력을 계속했다는 결과다. 사람에게 ‘이상하면 조심하라’고 말하는 것만으로는 부족할 수 있다. 신뢰할 수 있는 입력 화면을 사용자가 더 쉽게 확인할 수 있도록 만드는 방향이 필요해 보인다.

다음에는 패스키처럼 사이트와 인증 수단을 연결하는 방식이 이런 화면 혼동을 얼마나 줄일 수 있는지 읽어보고 싶다. 직접 확인해 본다면 실제 비밀번호를 입력하지 않는 **정적 화면 비교**를 만들어, 브라우저가 그린 영역과 웹페이지가 그린 영역을 구분하는 일이 얼마나 어려운지 살펴보고 싶다.

결국 비밀번호 관리자가 가짜 사이트에서 자동 완성을 하지 않는 것과, 사용자가 가짜 비밀번호 관리자 화면을 알아보는 것은 다른 문제다. 이 논문은 두 번째 문제가 실제 사용자 실험에서도 나타날 수 있음을 보여줬다.

<br>

## 참고 페이지

- Claudio Anliker, Daniele Lain, Srdjan Čapkun, [*Phishing Attacks against Password Manager Browser Extensions*](https://www.usenix.org/conference/usenixsecurity25/presentation/anliker), USENIX Security 2025.
- [공개 논문 PDF](https://www.usenix.org/system/files/usenixsecurity25-anliker.pdf). 본문의 인원과 비율은 논문 Section 6, Table 2를 기준으로 정리했다.
