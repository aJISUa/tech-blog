---
title: "[ECC UX/UI] 15주차: 실전 피그마 PART 6, 디자인이 살아 움직이는 프로토타입"
date: 2026-12-22 12:00:00 +0900
series: "ECC UX/UI"
categories:
  - 동아리
tags:
  - UX
  - UI
  - Figma
  - 프로토타입
  - 인터랙션
  - 스마트 애니메이트
  - 인터랙티브 컴포넌트
excerpt: "『실전 피그마』 PART 6 '디자인이 살아 움직이는 프로토타입 만들기'를 읽었다. 트리거, 액션, 애니메이션, 이징으로 이루어진 인터랙션 설정을 익히고, 온보딩 페이지, 스크롤 포지션과 방향, 스마트 애니메이트, 인터랙티브 컴포넌트, FAB, 로딩 스피너 실습을 Figma 파일에 책 수치대로 만들어 정리했다."
toc: true
toc_sticky: true
---

ECC UX/UI 팀 15주차 스터디. 범위는 『실전 피그마』 PART 6 '디자인이 살아 움직이는 프로토타입 만들기'로 책의 214~265쪽이다. 12월 27일까지가 15주차 기간이었다.

13·14주차는 기말고사 기간이라 쉬었다. 그 전 12주차에는 『UX·UI 디자인 교과서』 3부 7장 '프로토타이핑'을 읽었고, 피그마는 9주차의 PART 5 '컴포넌트 & 배리언츠 적용하기'가 마지막이었다. 이번 주는 그 둘이 만나는 자리다. 교과서에서 글로 읽은 프로토타입을 피그마에서 직접 만들고, PART 4의 오토 레이아웃과 PART 5의 컴포넌트·배리언츠로 만든 화면에 움직임을 붙인다. 교재도 2장의 버튼은 PART 4의 3장 '버튼 만들기'를, 6장의 체크박스와 버튼은 PART 5의 5장 '체크리스트 만들기'와 6장 '버튼 배리언츠 구성하기'를 참고하라고 안내한다. 여덟 장은 이렇게 나뉜다.

| 장 | 제목 | 쪽 | 성격 |
| --- | --- | --- | --- |
| 1장 | 프로토타입 속성 살펴보기 | 216~219 | 이론과 실습. 프레임 연결과 인터랙션 옵션 |
| 2장 | 온보딩 페이지 프로토타이핑하기 | 220~231 | 활용 예제. 버튼 탭과 드래그로 화면 전환 |
| 3장 | 스크롤 포지션 설정하기 | 232~238 | 실습. Fixed, Sticky |
| 4장 | 원하는 대로 스크롤 설정하기 | 239~244 | 실습. Overflow 방향 |
| 5장 | 스마트 애니메이트 살펴보기 | 245~247 | 실습 |
| 6장 | 인터랙티브 컴포넌트 살펴보기 | 248~254 | 활용 예제. 체크박스, 토글 스위치, 버튼 |
| 7장 | 튀어나오는 FAB 애니메이션 만들기 | 255~259 | 실습 |
| 8장 | 자동으로 돌아가는 로딩 스피너 만들기 | 260~265 | 실습 |

1장은 인터랙션을 이루는 옵션을 한 번에 훑는 장이고, 2~8장은 그 옵션을 하나씩 골라 쓰는 실습이다. 2~4장은 프레임과 프레임 사이의 전환과 스크롤을, 5~8장은 Smart animate와 배리언츠를 이용한 움직임을 다룬다. 실습은 이번에도 Figma 파일의 'PART 6' 페이지에 섹션 01~08로 책 수치대로 만들었다. 이 글의 캡처는 모두 그 파일에서 결과물만 내보낸 것이다. 프로토타입은 움직임이 주제라서, 캡처에는 연결된 프레임들과 전후 상태처럼 정지 화면으로 보여 줄 수 있는 것만 담았다. 글꼴은 앞 주차와 같은 이유로 한글은 Noto Sans KR, 영문·숫자는 Inter로 대신했다. 커뮤니티 파일과 플러그인으로 가져오는 스테이터스 바, 일러스트, 사진, 아이콘은 같은 자리에 직접 그린 도형으로 대신했다.

## 1장. 프로토타입 속성 살펴보기

교재는 프로토타입을 이렇게 정의한다.

> 디자인이 완성된 후 최종적으로 개발하기 이전에, 사용자 경험과 유저 플로우를 테스트하고 검증할 수 있는 초기 모형을 프로토타입(Prototype)이라고 한다.

피그마에서는 디자인이 완료된 프레임을 서로 연결해 프로토타입을 만든다. 오른쪽 사이드 바에서 (Prototype) 탭을 선택하거나 `Shift+E`를 누르면 프로토타입 모드로 바뀐다.

### 프레임 연결하기

프로토타입 모드에서 프레임과 프레임을 연결하면 인터랙션이 만들어진다. 연결 하나는 세 가지로 이루어진다.

| # | 요소 | 내용 |
| --- | --- | --- |
| 1 | 핫스팟(Hotspot) | 인터랙션이 실행되는 부분. 동그란 조절점을 드래그해 설정한다. 프레임 내부의 버튼 같은 오브젝트를 핫스팟으로 하거나 프레임 자체를 핫스팟으로 할 수도 있다 |
| 2 | 연결선(Connection) | 핫스팟과 대상 지점을 연결하는 선. 연결선을 선택하면 인터랙션의 세부 옵션을 조절할 수 있다 |
| 3 | 대상(Destination) | 인터랙션의 목적지가 되는 프레임 |

| 단계 | 할 일 | 수치·결과 |
| --- | --- | --- |
| 01 | `F` → 오른쪽 사이드 바에서 'iPhone 14' | 390×844 |
| 02 | 같은 크기의 프레임을 하나 더 만들고 `Ctrl+R`로 이름 변경 → `T`로 각 프레임 안에 이름에 맞는 텍스트 | 'Frame A', 'Frame B' / 'A', 'B' |
| 02 | `Shift+E`로 프로토타입 모드 전환 → 'A' 프레임의 핫스팟 클릭 | |
| 03 | 'A'의 핫스팟을 드래그해 'B'와 연결 | 인터랙션 상세 설정 모달이 열린다 |

![Frame A와 Frame B]({{ '/assets/images/club-ecc-ux-ui/figma-p6-frame-connect.png' | relative_url }})

390×844 프레임 두 개에 'A'와 'B'만 넣은 결과다. 화면에 보이는 것은 이것뿐이고, 프로토타입 모드에서 Frame A의 오른쪽 가운데 핫스팟을 Frame B로 끌어 연결선을 하나 만들어 두었다. 설정은 교재 그림의 기본값 그대로 On click → Navigate to → Frame B → Instant다. 미리 보기에서 A를 클릭하면 애니메이션 없이 바로 B로 바뀐다. 2장부터의 실습은 모두 이 연결선 하나의 옵션을 바꾸거나, 핫스팟을 프레임 대신 버튼에 거는 식으로 만들어진다.

### 인터랙션 세부 설정 모달

03단계에서 열리는 모달에는 위에서부터 항목이 여섯 개 있다. 교재 그림은 On click, Navigate to, Frame B, Instant, State management, Reset scroll position에 차례로 번호를 붙였다.

| 항목 | 그림의 값 | 뜻 |
| --- | --- | --- |
| 트리거(Trigger) | On click | 인터랙션을 실행하기 위한 사용자 행동 |
| 액션(Action) | Navigate to | 사용자가 핫스팟에서 트리거를 실행했을 때 상호작용하는 방식 |
| 대상(Destination) | Frame B | 인터랙션이 끝나는 지점 |
| 애니메이션(Animation) | Instant | 인터랙션이 실행되는 움직임 |
| 이징 및 스프링 애니메이션 | (Instant에서는 보이지 않는다) | 애니메이션이 전환되는 동안의 가속이나 움직임 |
| State management | | 프레임 간 상호작용이 일어날 때 오브젝트의 속성을 초기화한다 |

그림과 본문의 번호가 조금 어긋난다. 그림은 5번이 State management, 6번이 Reset scroll position인데, 본문 설명은 5번이 이징 및 스프링 애니메이션, 6번이 State management다. Reset scroll position은 그림에 체크박스로만 나오고 본문 설명은 없다. 위 표는 본문 순서를 따랐다.

### 트리거

트리거는 열 가지다.

| 트리거 | 동작 | 비고 |
| --- | --- | --- |
| On click / On tap | 마우스를 클릭하거나 손가락으로 터치하면 실행 | (Prototype) 탭의 Device 설정에 따라 이름이 바뀐다 |
| On drag | 오브젝트를 드래그할 때 실행 | 화면을 스와이프하거나 당겨서 새로고침하는 인터랙션 |
| While hovering | 오브젝트 위에 마우스 커서가 있을 때만 실행 | 툴 팁이나 버튼의 상태값 표현. 커서가 사라지면 액션이 사라지고 원래 상태로 돌아간다 |
| While pressing | 오브젝트를 길게 누르거나 터치하는 동안에만 실행 | |
| Key/Gamepad | 지정한 키를 누르면 실행 | |
| Mouse enter | 커서가 지정된 오브젝트 안에 들어가는 순간 실행 | While hovering과 달리 커서가 사라져도 실행된 액션은 취소되지 않는다 |
| Mouse leave | 오브젝트 위에서 커서가 사라지면 실행 | |
| Mouse down / Touch down | 마우스를 처음 클릭하거나 모바일 기기에서 화면에 손가락이 닿을 때 실행 | |
| Mouse up / Touch up | 클릭 중이던 마우스에서 손을 떼거나 손가락이 떨어질 때 실행 | |
| After delay | 일정 시간이 지나면 자동으로 실행 | 최상위 프레임에서만 적용할 수 있다 |

이름이 비슷한 While hovering과 Mouse enter는 커서가 나간 뒤가 다르다. While hovering은 커서가 올라가 있는 동안만 유지되고 나가면 원래대로 돌아간다. Mouse enter는 들어가는 순간 한 번 실행되고 그 결과가 남는다. 6장의 버튼이 While hovering을, 8장의 스피너가 After delay를 쓴다.

### 액션과 애니메이션

액션도 열 가지다.

| 액션 | 동작 |
| --- | --- |
| Navigate to | 대상으로 지정한 프레임으로 이동한다 |
| Change to | 지정한 컴포넌트와 교체한다. 배리언츠 안에서만 설정할 수 있다 |
| Back | 현재 프레임에 도달하기 이전의 프레임으로 이동한다 |
| Set variable | 변수를 설정한다 |
| Conditional | if / else 조건문으로 액션이 실행되기 전 조건이 충족되는지 확인한다 |
| Scroll to | 프레임 내에 지정된 오브젝트로 스크롤한다 |
| Open link | 외부 URL을 연다 |
| Open overlay | 현재 프레임 위로 지정한 프레임을 띄운다 |
| Swap overlay | 열려 있는 오버레이를 다른 오버레이와 교체한다 |
| Close overlay | 오버레이를 닫는다 |

이번 PART의 실습에서 쓰는 액션은 Navigate to와 Change to 둘뿐이다. 프레임과 프레임을 이으면 Navigate to, 배리언츠 안의 컴포넌트끼리 이으면 Change to가 된다.

애니메이션은 여섯 가지다.

| 애니메이션 | 동작 |
| --- | --- |
| Instant | 인터랙션이 즉시 실행된다 |
| Dissolve | 프레임이 서로 교차되며 서서히 전환된다 |
| Smart animate | 같은 이름을 가지고 있는 오브젝트의 속성 변경 내용을 인식하고 움직임을 선형으로 표현한다 |
| Move in / out | 기존 프레임 위로 대상 프레임을 밀어 넣거나 밀어낸다. Slide와 달리 기존 프레임은 움직이지 않는다 |
| Push | 새로운 프레임이 기존 프레임을 밀어내며 전환된다. 사진 앨범 등에서 이미지를 넘겨보는 인터랙션에 쓴다 |
| Slide in / out | 기존 프레임 위로 대상 프레임을 밀어 넣거나 밀어낸다. Move와 달리 기존 프레임을 서서히 이동한다 |

Move, Slide, Push는 모두 대상 프레임이 밀려 들어오는 전환이고, 기존 프레임이 어떻게 되는지가 다르다. Move는 기존 프레임이 그대로 있고, Slide는 기존 프레임도 서서히 움직이고, Push는 기존 프레임이 대상 프레임에 밀려 나간다.

### 이징과 스프링

이징 및 스프링 애니메이션은 수학적 곡선으로 애니메이션이 전환되는 동안의 가속이나 움직임 같은 세부 설정을 바꾸는 옵션이다. 이징 여덟 가지와 스프링 다섯 가지가 있다.

| 구분 | 옵션 | 동작 |
| --- | --- | --- |
| 이징 | Linear | 일정한 속도로 움직인다 |
| | Ease in | 천천히 시작되고 끝날 때 가속한다. 전환이 느리게 시작되기 때문에 제품이 느리다는 인상을 줄 수 있다 |
| | Ease out | 빠르게 시작되고 천천히 끝난다. 시각적 피드백이 빠르게 이루어지기 때문에 일반적으로 사용되는 옵션이다 |
| | Ease in and out | 천천히 시작되고 중간에 속도가 빨라지며 끝날 때 다시 느려진다 |
| | Ease in back | 시작할 때 키프레임을 벗어나 바운스 효과를 주며 끝날 때 가속한다 |
| | Ease out back | 빠르게 시작되고 끝날 때쯤 키프레임을 벗어나 바운스 효과를 준다 |
| | Ease in and out back | 시작과 끝 모두 바운스 효과를 준다 |
| | Custom bezier | 베지어 곡선 옵션을 수동으로 설정한다 |
| 스프링 | Gentle | 기본 스프링 애니메이션 |
| | Quick | Gentle보다 약간 빠른 속도의 스프링 애니메이션 |
| | Bouncy | 바운스 효과를 극적으로 설정한다 |
| | Slow | 스프링 애니메이션을 천천히 실행한다 |
| | Custom spring | 스프링 곡선 옵션을 수동으로 설정한다 |

뒤의 실습이 이 가운데 무엇을 골랐는지 미리 모아 두면 이렇다.

| 장 | 인터랙션 | 이징 – 시간 |
| --- | --- | --- |
| 2장 | 온보딩 Push | Ease out – 300ms |
| 5장 | 별 Smart animate | Slow – 600ms |
| 6장 | 토글 스위치 | Gentle – 200ms |
| 6장 | 버튼 hover·active | Ease out – 300ms |
| 7장 | FAB | Gentle – 200ms |
| 8장 | 로딩 스피너 | Linear – 200ms |

화면 전환과 버튼 상태에는 교재가 일반적으로 쓴다고 한 Ease out을, 손잡이나 버튼이 움직이는 곳에는 기본 스프링인 Gentle을 썼다. Linear는 일정한 속도로 계속 돌아야 하는 스피너에만 쓰였다.

## 2장. 온보딩 페이지 프로토타이핑하기

온보딩은 서비스를 처음 접하는 사용자들에게 서비스 내용을 간략하게 소개하는 페이지다. 화면 세 장을 만들고, 버튼을 누르거나 화면을 쓸어넘겨 다음 화면으로 넘어가게 한다. 절이 일곱 개인 긴 예제인데, 앞의 세 절은 화면을 만드는 일이고 뒤의 네 절이 프로토타입이다.

### 화면 만들기

| 절 | 단계 | 할 일 | 수치·설정 |
| --- | --- | --- | --- |
| 리소스 | 01 | `F` → 'iPhone 14' 프레임 3개 → `Ctrl+R` | 390×844, 'Onboarding – 1', '– 2', '– 3' |
| | 02~04 | 피그마 커뮤니티에서 'ios toolkit' 검색 → 스테이터스 바를 가져와 검은색 노치 영역을 지우고 모든 프레임에 붙여넣기 | 'iOS 15 UI Kit for Figma', 390×47 |
| 일러스트·문자열 | 01~02 | 리소스 도구(`Shift+I`) → (Plugins) → 'Blush' → 일러스트를 각 프레임 가운데에 배치 | Black Cat, Jack O Lantern, Chunky Bat |
| | 03~04 | `T`로 제목(Title)과 내용(Description) → Description은 'Auto height', 양옆 마진 24가 되는 너비 → 둘 다 가운데 정렬, Description은 세로 정렬 위쪽 | Pretendard Bold 32 / Medium 18, 너비 342 |
| | 05~07 | (Plugins) → 'Lorem ipsum' → Title은 '2 Words', Description은 '1 Sentences'로 〈Generate〉 | |
| 인디케이터·버튼 | 01~02 | `R`로 사각형 → Corner radius → 색 → 3개로 복제해 `Shift+A` | 8×8, 4, CACACA, 'indicator' / 간격 8, 'indicator-wrap' |
| | 03~04 | 첫 번째 indicator의 너비와 색 변경 → 각 프레임에 붙여넣고 색이 들어간 indicator를 단계에 맞게 옮긴다 | 16×8, FF2F2F |
| | 05~06 | 버튼을 만들어 'Create component' → 각 프레임에 배치 → 세 번째 버튼 라벨 변경 | 'button', 342×Hug, '다음'·'다음'·'시작하기' |

버튼은 Pretendard Semibold 18에 텍스트 FFFFFF, 패딩 가로 24·세로 20, 프레임 색 1465FE, 너비 342다. 화면을 만드는 세 절에 붙은 TIP과 설명은 이렇다.

- 스테이터스 바나 홈 인디케이터 같은 시스템 요소는 디자인에 직접 나타날 필요는 없지만, 더 사실적인 프로토타입을 위해 커뮤니티 툴킷을 활용하면 효과적이다. 안드로이드를 기준으로 작업한다면 'Material'을 검색한다
- 검은색 노치 영역은 프로토타입의 디바이스 목업에서 자동으로 처리되기 때문에 디자인에서는 지운다
- Blush는 다양한 일러스트레이션을 부분적으로 무료로 제공하는 플러그인이다
- Lorem ipsum 플러그인의 Settings에서 'Close plugin after generating text'의 체크를 해제하면 텍스트를 넣은 뒤에도 플러그인이 꺼지지 않는다
- 오토 레이아웃 안의 순서는 방향키로 바꿀 수 있다. 색이 들어간 indicator를 옮길 때 쓴다

교재의 글자 설정 상자에는 Title '자간 40', Description '자간 24'라고 적혀 있다. 5주차에 본 것과 같은 표기이고, Description의 텍스트 상자가 342×24인 것과 맞는 줄 높이 값으로 넣었다.

### 버튼으로 넘기기와 쓸어넘기기

| 절 | 단계 | 할 일 | 수치·설정 |
| --- | --- | --- | --- |
| 버튼 | 01 | `Shift+E` → 빈 캔버스 선택 → 오른쪽 Device에서 작업한 프레임과 같은 디바이스 | iPhone 14 |
| | 02 | 'Onboarding – 1'의 버튼을 선택하고 핫스팟을 드래그해 'Onboarding – 2'와 연결 | |
| | 03 | 트리거 → 애니메이션 → 방향 → 'Animate matching layers' 체크 → 이징과 시간 | On tap / Push / ← / Ease out, 300ms |
| | 04 | 'Onboarding – 2'의 버튼을 'Onboarding – 3'과 연결, 설정 동일 | |
| 쓸어넘기기 | 01~02 | 'Onboarding – 1' 프레임 자체에 핫스팟을 설정해 'Onboarding – 2'와 연결 → 트리거만 변경 | On drag, 나머지 동일 |
| | 03 | 'Onboarding – 2' 프레임을 'Onboarding – 3'과 연결 | On drag, 나머지 동일 |
| | 04~05 | 'Onboarding – 1' 선택 → Flow starting point의 플로우 이름 → `Shift+Spacebar`로 미리 보기 | 'Onboarding' |
| | 06~07 | 'Onboarding – 3'의 핫스팟을 'Onboarding – 2'와 연결 → 방향만 변경 | On drag / Push / → |
| | 08 | 'Onboarding – 2'를 'Onboarding – 1'과 연결 | On drag / Push / → |

03단계의 설정에는 TIP이 세 줄 붙어 있다. 애니메이션을 Push로 지정하면 다음 프레임이 움직이는 방향을 정할 수 있다. 'Animate matching layers'를 체크하면 화면이 전환될 때 'button'이나 'indicator-wrap' 같은 디자인 요소가 매번 사라지고 다시 나타나는 불필요한 애니메이션을 방지할 수 있다. 300ms는 프레임 전환 시간이 0.3초라는 뜻이다. Device 패널에 대해서는, 프로토타입을 제작하는 프레임 크기와 동일한 크기의 디바이스를 선택해야 한다고 적혀 있다. 같은 패널의 Background는 프레젠테이션 모드에서의 배경 색상이고 교재 그림은 000000이다.

![온보딩 세 화면과 인디케이터를 만든 순서]({{ '/assets/images/club-ecc-ux-ui/figma-p6-onboarding.png' | relative_url }})

위가 완성된 'Onboarding – 1', '– 2', '– 3'이고, 아래 줄은 인디케이터를 만든 순서다. 8×8 원 하나, 간격 8로 세 개를 묶은 'indicator-wrap', 그리고 현재 단계만 16×8 빨간색으로 바꾼 세 가지 배치다. 세 화면은 일러스트와 문구, 빨간 indicator의 자리, 마지막 버튼의 라벨만 다르고 스테이터스 바와 버튼, 인디케이터의 위치는 같다. 그래서 Push로 화면이 밀려 넘어갈 때 Animate matching layers가 의미를 가진다. 이름이 같은 'button'과 'indicator-wrap'은 화면과 함께 밀려 나갔다가 다시 들어오지 않고 제자리에 남는다.

Title과 Description의 문구는 Lorem ipsum이 만드는 무작위 문자열이라서 교재 그림에 찍힌 문구를 그대로 넣었다. 교재 224쪽 패널에는 indicator의 좌표가 X 195, Y 766으로 찍혀 있는데, 이 값을 'indicator-wrap'에 그대로 쓰면 버튼과 겹친다. 그래서 완성 그림의 배치를 따라 버튼 위쪽에 놓았다. 버튼의 모서리는 교재에 수치가 없어 12로 정했다.

화면에는 보이지 않지만 이 세 프레임에는 인터랙션이 여섯 개 걸려 있다.

| # | 출발(핫스팟) | 대상 | 트리거 | 애니메이션 |
| --- | --- | --- | --- | --- |
| 1 | Onboarding – 1의 button | Onboarding – 2 | On tap | Push ←, Animate matching layers, Ease out 300ms |
| 2 | Onboarding – 2의 button | Onboarding – 3 | On tap | 위와 같다 |
| 3 | Onboarding – 1 (프레임) | Onboarding – 2 | On drag | Push ← |
| 4 | Onboarding – 2 (프레임) | Onboarding – 3 | On drag | Push ← |
| 5 | Onboarding – 3 (프레임) | Onboarding – 2 | On drag | Push → |
| 6 | Onboarding – 2 (프레임) | Onboarding – 1 | On drag | Push → |

1장에서 핫스팟은 오브젝트일 수도 있고 프레임 자체일 수도 있다고 한 것이 여기서 갈린다. 1~2번은 버튼이 핫스팟이고, 3~6번은 프레임이 핫스팟이다. 가운데 화면인 'Onboarding – 2'에는 On drag가 두 개 걸리는데, 3으로 가는 것은 Push ←, 1로 돌아가는 것은 Push →다. 07단계의 Why?가 이유를 적어 두었다. 페이지 전환 방향을 반대로 지정해야 하기 때문에 화살표 방향만 오른쪽으로 지정한다. 미리 보기에서 오른쪽에서 왼쪽으로 드래그하면 다음 화면으로, 왼쪽에서 오른쪽으로 드래그하면 이전 화면으로 넘어간다. 프로토타입 실행 중에 `R`을 누르면 첫 화면으로 돌아간다.

교재 226쪽에는 'Onboading – 3', 228쪽에는 'Onbarding – 2'라는 표기가 있는데 모두 Onboarding의 오타다.

### 실행하기

완성한 프로토타입은 툴 바 오른쪽 상단의 'Prototype view' 아이콘 옆 확장 아이콘에서 'Present'나 'Preview'를 골라 실행한다.

| 비교 | Present | Preview |
| --- | --- | --- |
| 단축키 | `Ctrl+Alt+Enter` | `Shift+Spacebar` |
| 실행되는 곳 | 새로운 탭이 열리며 프레젠테이션 뷰가 실행된다 | 작업 중인 탭 내부에 [Preview] 창이 실행된다 |
| 특징 | (Prototype) 탭에서 설정한 Device의 목업이 나타나 실제 기기에서 어떻게 보이는지 확인할 수 있다. 오른쪽 상단의 〈Share prototype〉으로 테스트 용도로 공유한다 | 같은 탭에 표시되므로 수정 내역을 빠르게 확인할 수 있다 |

모바일 기기에서도 확인할 수 있다. 앱스토어나 플레이스토어에서 'Figma' 앱을 설치하면 자신의 기기로 디자인과 프로토타입을 볼 수 있다. 다만 작업한 프레임 크기와 앱을 실행하는 디바이스의 크기가 다르면 디자인이 제대로 보이지 않을 수 있다.

| 상황 | 결과 |
| --- | --- |
| iPhone 14(390×844)로 만든 프로토타입을 안드로이드(360×800)에서 확인 | 디자인이 잘려 보인다 |
| 더 큰 iPhone 14 Pro Max(430×932)에서 확인 | 공간이 남는다 |

그래서 교재는 글자 크기나 간격을 정확하게 확인하려면 디바이스의 1배수 해상도와 작업 프레임 크기를 일치시킨 후 확인하라고 한다. 5주차 PART 1에서 본 해상도와 배수가 프로토타입 확인에서 다시 나온다.

## 3장. 스크롤 포지션 설정하기

콘텐츠의 길이가 모바일 디바이스의 높이보다 길어지면, 기본 프레임 크기를 벗어나는 콘텐츠는 자동으로 스크롤된다. 이때 특정 오브젝트의 포지션을 지정해, 스크롤할 때 함께 스크롤되게 하거나 특정 위치에 고정할 수 있다. (Prototype) 탭 Scroll behavior 패널의 Position에서 고른다.

| Position | 동작 |
| --- | --- |
| Scroll with parent | 부모 프레임과 함께 스크롤된다 |
| Fixed (stay in place) | 제자리에 고정된다 |
| Sticky (stop at top edge) | 스크롤하다가 맨 위쪽을 지나가면 위쪽에 고정된다 |

### 이미지가 있는 섹션 만들기

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | `F` → 'iPhone 14' → 이름 | 390×844, 'Position' |
| 02~03 | 프레임을 만들어 색을 넣고 안쪽에 텍스트 → 'Position' 위쪽에 배치 | 390×56, FF523A, 'Header' FFFFFF, 'header – 1' |
| 04 | `R`로 사각형 3개 → Corner radius → `Shift+A` → 간격 | 342×320, 24, 간격 16, 'contents' |
| 05~06 | 'Position'의 세로를 늘리고 'contents' 배치 → 'header'와 'contents'를 `Alt`+드래그해 세 섹션 | 390×1160 → 390×3480 |
| 06 | 두 번째, 세 번째 header의 이름과 색 | 'header – 2' 000000, 'header – 3' 4131FF |
| 07~09 | 사각형을 모두 선택 → (Plugins) → 'Unsplash' → (Presets) 탭의 카테고리로 이미지를 넣고 header 텍스트를 카테고리 이름으로 | 'Abstract', 'Minimal', 'Food' |
| 10~11 | 프레임을 만들고 안에 버튼을 넣어 'Position' 맨 아래쪽에 배치 | 390×80 'button-wrap', 버튼 342×64 |

### Fixed와 Sticky

| 절 | 단계 | 할 일 | 결과 |
| --- | --- | --- | --- |
| Fixed | 01 | 'Position'을 선택하고 `Shift+Spacebar` | header와 contents 등 모든 요소가 스크롤된다 |
| | 02 | 첫 번째 header 선택 → Position을 'Fixed'로 | 스크롤해도 첫 번째 header가 고정된다 |
| | 03 | 맨 아래의 'button-wrap' 선택 → Constraints | Bottom |
| | 04 | 'button-wrap'의 Position을 'Fixed'로 | [Preview] 창 아래쪽에 button-wrap이 고정된다 |
| Sticky | 01 | 세 가지 header 프레임을 모두 선택 → Position을 'Sticky (stop at top edge)'로 | |
| | 02 | Layer 패널에서 `Ctrl+[`, `Ctrl+]`로 레이어 순서 정렬 | 위에서부터 'header 3', 'header 2', 'header 1' |
| | 03 | [Preview] 창에서 스크롤 | 디자인 가운데에 있던 header가 맨 위쪽을 지나가면 위쪽으로 고정된다 |

Fixed의 04단계에 이 장의 요점이 있다.

> Fixed 옵션과 Constraints를 활용하면 프로토타입 안에서 특정 오브젝트가 고정되는 위치를 지정할 수 있다.

Fixed는 고정할지 말지만 정하고, 어디에 고정되는지는 Constraints가 정한다. 'button-wrap'은 3480 높이 프레임의 맨 아래에 놓여 있어서, Constraints를 Bottom으로 두어야 844 높이의 미리 보기 화면에서도 아래쪽 끝에 붙는다. 5주차 PART 3에서 프레임의 Constraints를 익힌 것이 8주차의 Absolute position에 이어 여기서 한 번 더 쓰인다.

![스크롤 장면 셋: Fixed, Sticky로 두 번째 header가 올라오는 장면, 세 번째 header가 고정된 장면]({{ '/assets/images/club-ecc-ux-ui/figma-p6-scroll-position.png' | relative_url }})

390×3480 프레임은 한 장에 담기에 너무 길어서, 미리 보기에서 스크롤했을 때의 장면을 390×844 크기로 옮겨 놓은 세 장을 실었다. 사진 자리에는 Unsplash 이미지 대신 카테고리 느낌의 그라디언트를 채웠다. 왼쪽은 Fixed 장면이다. 콘텐츠는 위로 올라가서 Abstract header 아래에 앞 사각형의 끝이 조금 걸쳐 있는데, header와 아래쪽 버튼은 제자리에 있다. 가운데는 header 세 개를 Sticky로 바꾼 뒤의 장면으로, 콘텐츠 가운데에 있던 Minimal header가 Abstract header 바로 아래까지 올라와 있다. 오른쪽은 더 내려가 Food header가 맨 위에 고정된 장면이다. 세 장 모두 버튼은 아래쪽에 그대로 있다.

오른쪽 장면에서는 Food header만 보인다. Sticky 02단계에서 레이어를 header 3이 맨 위, header 1이 맨 아래가 되게 정렬해 두었기 때문에, 나중에 올라온 header가 앞의 header 위에 놓인다.

교재 236쪽에는 'Postion' 프레임이라는 표기가 있는데 Position의 오타다. 그리고 header의 이름이 만드는 단계에서는 'header – 1'인데 238쪽 Layer 패널 그림에서는 'header 1'이다.

## 4장. 원하는 대로 스크롤 설정하기

피그마에서는 콘텐츠가 프레임을 벗어나는(Overflow) 경우 해당 프레임을 선택해 스크롤을 정의할 수 있다. 스크롤을 정의할 프레임을 선택하고 (Prototype) 탭 Scroll behavior 패널의 Overflow에서 고른다.

| Overflow | 동작 |
| --- | --- |
| No scrolling | 스크롤하지 않는다 |
| Horizontal | 수평 방향으로 스크롤한다 |
| Vertical | 수직 방향으로 스크롤한다 |
| Both directions | 모든 방향으로 스크롤한다 |

| 절 | 단계 | 할 일 | 수치·설정 |
| --- | --- | --- | --- |
| 수평 | 01~02 | `F` → 'iPhone 14' → 이름 → `T`로 'Gallery' | 390×844, 'Scroll' / Pretendard Semibold 20 |
| | 03 | `R`로 사각형을 텍스트 16px 아래에 → Corner radius → 복제 → `Shift+A` → 간격 | 160×160, 4, 간격 16, 'img-wrap' |
| | 04 | 사각형을 `Ctrl+D`로 총 4개 → 'Unsplash'로 이미지 채우기 | 688×160 |
| | 05 | 'img-wrap'의 너비를 줄여 이미지들보다 작게 → Overflow | 358, 'Horizontal' |
| | 06 | 'Scroll'을 선택하고 `Shift+Spacebar` | 가로로 스크롤된다 |
| 모든 방향 | 01~02 | 'Gallery'를 복제해 'Wallpaper'로 → 그 아래에 프레임 | 'img-wrap' 48px 아래 / 358×460, 16px 아래, 'wallpaper-wrap' |
| | 03~04 | `R`로 프레임보다 큰 사각형을 만들어 'wallpaper-wrap' 안으로 → 'Unsplash'의 'wallpaper' 카테고리 | 1,000×1,000 |
| | 05~06 | 'wallpaper-wrap'의 Overflow → [Preview]에서 드래그 | 'Both directions' |

![Scroll 프레임: 가로로 스크롤되는 Gallery와 모든 방향으로 스크롤되는 Wallpaper]({{ '/assets/images/club-ecc-ux-ui/figma-p6-scroll-overflow.png' | relative_url }})

위쪽 Gallery 줄에서 세 번째 사각형이 오른쪽 끝에서 잘려 있다. 'img-wrap'의 너비를 358로 줄였기 때문에 688 너비의 사각형 네 개 가운데 두 개와 조금만 보이고, 나머지는 가로 스크롤로 나온다. 아래쪽 Wallpaper는 358×460 프레임 안에 1,000×1,000 사각형의 한 부분만 보이는 상태다. 미리 보기에서 이 영역을 드래그하면 상하좌우로 움직인다. 이미지는 여기서도 그라디언트로 대신했다.

스크롤이 되는 조건은 하나다. 콘텐츠의 크기가 프레임보다 클 때만 스크롤을 설정할 수 있다. 콘텐츠와 프레임의 크기가 같으면 Overflow 옆에 '!' 아이콘이 나타나 스크롤할 수 없는 상태를 알린다. 모든 방향 03단계의 Why?도 같은 말을 한다. 프레임보다 이미지가 크기 때문에 스크롤을 설정할 수 있다.

'img-wrap'의 너비를 최상위 프레임의 끝까지 맞추지 않고 358로 줄인 데에도 이유가 있다. 스크롤되는 콘텐츠는 프레임의 끝부분까지 스크롤된다. 'img-wrap'을 최상위 프레임의 끝까지 맞추면 가로 스크롤을 끝까지 했을 때 기기 끝부분과 이미지 끝부분이 겹쳐 보인다. 양옆 마진 16을 고려해 프레임 크기를 줄여야 끝까지 넘겼을 때 적당한 여백이 남는다. 가로 스크롤은 클릭한 채 드래그하거나 `Shift`를 누른 채 마우스 휠을 돌려 실행한다. Both directions는 지도나 확대된 이미지를 탐색하는 스크롤에 쓴다고 교재가 덧붙인다.

3장과 4장은 같은 Scroll behavior 패널을 쓰지만 설정하는 대상이 다르다.

| 비교 | 3장 스크롤 포지션 | 4장 스크롤 방향 |
| --- | --- | --- |
| 패널 항목 | Position | Overflow |
| 설정하는 대상 | 스크롤되는 프레임 안의 오브젝트 | 스크롤할 프레임 자체 |
| 옵션 | Scroll with parent, Fixed, Sticky | No scrolling, Horizontal, Vertical, Both directions |
| 조건 | 부모 프레임이 스크롤되어야 의미가 있다 | 콘텐츠가 프레임보다 커야 한다 |

## 5장. 스마트 애니메이트 살펴보기

스마트 애니메이트(Smart animate)는 프로토타입을 더 풍부하고 효과적으로 만드는 애니메이션 옵션이다. 교재의 설명을 그대로 옮기면 이렇다.

> 동일한 구조와 이름을 가진 레이어를 찾아 변화한 부분을 자동으로 인식하고, 위치, 크기, 색상, 불투명도, 코너 둥글기 등 선형적으로 표현할 수 있는 옵션에 따라 자동으로 애니메이션을 생성한다.

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | `F`로 프레임 2개 → 이름 | 400×400, 'Frame A', 'Frame B' |
| 02 | 별 도구로 'Frame A' 안에 별 → 가운데 하단에 배치 → 색 → 이름 | 160×160, 노란색 FFD43E, 'Star' |
| 03 | 'Star'를 복사해 'Frame B'에 붙여넣기 → 가운데 상단에 배치 → 색 | 보라색 |
| 04 | 'Frame B'의 'Star' 크기와 회전 | 200×200, 180° |
| 05 | `Shift+E` → 'Frame A'와 'Frame B' 연결 → 트리거 → 애니메이션 | On click, Smart animate, Slow – 600ms |
| 06 | 반대로 'Frame B'에서 'Frame A'로 가는 인터랙션 | 같은 설정 |
| 07 | 'Frame A'의 'Star' → Layer 패널의 불투명도 | 0% |
| 08 | 'Frame A'를 선택하고 `Shift+Spacebar` → 프레임 클릭 | 별이 회전하면서 위쪽으로 올라간다 |

03단계의 TIP이 조건이다. 양쪽 프레임에 있는 별의 레이어 이름은 같아야 한다. 07단계의 불투명도는 숫자 키패드 `0`을 빠르게 두 번 눌러도 0%가 된다.

![Frame A의 별, Frame B의 별, 미리 보기의 중간 장면]({{ '/assets/images/club-ecc-ux-ui/figma-p6-smart-animate.png' | relative_url }})

왼쪽은 07단계에서 불투명도를 0%로 내리기 전의 Frame A, 가운데는 Frame B, 오른쪽은 미리 보기에서 프레임을 클릭했을 때의 중간 장면을 겹쳐 그린 것이다. 완성된 Frame A는 별이 불투명도 0%라서 빈 프레임으로 보이기 때문에 내리기 전 상태를 실었다. 보라색은 교재에 색상 값이 없어 6A3FC9로 정했다. 두 프레임을 만들 때 한 일은 같은 별을 복사해 속성 다섯 가지를 바꾼 것이 전부다.

| Star의 속성 | Frame A | Frame B | 애니메이션에서 보이는 것 |
| --- | --- | --- | --- |
| 위치 | 가운데 하단 | 가운데 상단 | 위로 올라간다 |
| 크기 | 160×160 | 200×200 | 커진다 |
| 회전 | 0° | 180° | 회전한다 |
| 색 | 노랑 FFD43E | 보라 | 색이 바뀐다 |
| 불투명도 | 0% | 100% | 서서히 나타난다 |

중간 장면을 직접 그린 프레임은 하나도 없다. 인터랙션은 A에서 B로, B에서 A로 가는 두 개뿐이고, 그 사이의 600ms는 피그마가 채운다. 08단계의 TIP도 그렇게 정리한다. 스마트 애니메이트를 쓰면 'Frame A'와 'Frame B'에서 같은 이름을 가지는 오브젝트의 불투명도, 위치, 크기, 색상 변화값을 인지해 자동으로 애니메이션을 만든다. 이름이 다르면 두 별을 같은 오브젝트로 보지 않으므로 이어지는 움직임이 만들어지지 않는다. 뒤의 6~8장은 모두 이 규칙 위에서 만들어진다.

## 6장. 인터랙티브 컴포넌트 살펴보기

인터랙티브 컴포넌트는 배리언츠를 구성하는 다양한 컴포넌트들이 서로 연결되어 있고, 이를 통해 인터랙션을 설정할 수 있는 것을 말한다. 교재는 여러 개의 체크박스나 셀렉터를 프로토타입으로 만들 때 프레임을 개별적으로 생성할 필요가 없어서 훨씬 효율적이라고 소개한다. 9주차 PART 5에서 만든 배리언츠가 재료다.

### 체크박스

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | 빈 체크박스와 체크 표시된 체크박스 2개를 만든다 | 각 24×24, 프레임 이름은 모두 'checkbox' |
| 02 | 두 프레임 선택 → 툴 바 'Create component' 옆 확장 아이콘 → 'Create component set' | 'checkbox' 배리언츠 |
| 03 | 기본 프로퍼티 이름 → 값 | 'Checked' / 빈 체크박스 'false', 체크된 체크박스 'true' |
| 04 | `Shift+E` → 빈 체크박스에서 체크된 체크박스로 핫스팟 연결 | On click, Instant |
| 05 | 반대 방향 연결 | 같은 설정 |
| 06 | `F`로 프레임 → 체크박스 컴포넌트와 텍스트 → 이름 | 208×136, '장보기', '방 청소하기', '저녁 준비하기', 'check-list' |
| 07 | 'check-list'를 선택하고 `Shift+Spacebar` → 체크박스 클릭 | |

배리언츠 프레임을 선택하고 오른쪽 프로퍼티 패널의 기본 프로퍼티(Property 1)를 더블클릭하면 이름을 바꿀 수 있다. 그리고 04단계의 TIP이 1장의 액션 표와 이어진다. 배리언츠 내부에 있는 컴포넌트끼리 연결하면 인터랙션이 자동으로 'Change to'로 지정된다.

교재는 08단계에서 같은 체크리스트를 프레임으로 만들었을 때와 비교한다.

| 비교 | 프레임 방식 | 인터랙티브 컴포넌트 |
| --- | --- | --- |
| 필요한 화면 | 체크 상태마다 'check-list' 프레임을 따로 만든다. 교재 그림은 프레임 11개와 수많은 연결선이다 | 체크박스 컴포넌트 2개(false, true) |
| 인터랙션 | 체크박스마다 각 상태의 프레임으로 연결한다 | 배리언츠 안의 2개(false → true, true → false) |

체크박스 세 개의 켜짐과 꺼짐을 프레임으로 표현하려면 가능한 상태마다 화면이 하나씩 필요하다. 인터랙티브 컴포넌트에서는 상태가 화면이 아니라 체크박스 인스턴스 하나하나에 들어 있어서, 연결 두 개로 끝난다.

### 토글 스위치

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01~02 | `F`로 프레임 → 이름 → Corner radius → 색 | 40×24, 'toggle-switch', 12, BEBEBE |
| 03 | `O`로 원 → 이름 → 프레임 안 왼쪽 가운데에 배치 → Effects에 'Drop shadow' | 20×20, 'handle' / X 0, Y 1, Blur 4, 000000 15% |
| 04 | 'toggle-switch'를 `Alt`+드래그로 복제 → 프레임 색 → handle을 오른쪽 가운데로 | 2269F3 |
| 05 | 모두 선택 → 'Create component set' → 기본 프로퍼티 이름 → 값 | 'Selected' / 'false', 'true' |
| 06~07 | 회색 스위치를 파란색 스위치와 연결 → 반대 방향도 연결 | On click, Smart animate, Gentle – 200ms |
| 08 | `F`로 테스트용 프레임 → 'toggle-switch'를 붙여넣고 `Shift+Spacebar` | 400×400 |

체크박스는 Instant, 토글 스위치는 Smart animate다. 체크박스는 빈 상자와 체크된 상자가 즉시 교체되면 되지만, 토글 스위치는 손잡이가 왼쪽에서 오른쪽으로 미끄러져야 한다. 두 배리언츠에 'handle'이라는 같은 이름의 레이어가 있고 위치만 다르므로, 5장의 규칙대로 Smart animate가 그 위치 변화를 이어 준다.

### 버튼

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | 기본형 버튼 배리언츠를 만든다 → 기본 프로퍼티 이름 → 값 | 'State' / 'default', 'hover', 'active', 'disabled' |
| 02 | `Shift+E` → 'default'를 'hover'와 연결 → 트리거 → 애니메이션 | While hovering, Smart animate, Ease out – 300ms |
| 03 | 'hover'를 'active'와 연결 → 트리거만 변경 | While pressing |
| 04~05 | `F`로 테스트용 프레임 → 'default' 버튼 컴포넌트를 붙여넣고 `Shift+Spacebar` | 200×200 |

03단계의 Why?는 'disabled' 버튼은 비활성화 상태이기 때문에 별도의 인터랙션을 연결하지 않는다고 설명한다.

![체크박스, 토글 스위치, 버튼의 배리언츠와 테스트 프레임]({{ '/assets/images/club-ecc-ux-ui/figma-p6-interactive-components.png' | relative_url }})

보라색 점선으로 둘러싸인 것이 배리언츠이고 그 오른쪽이 테스트용 프레임이다. 첫 줄은 'checkbox' 배리언츠(false, true)와 'check-list', 그리고 미리 보기에서 '장보기'와 '저녁 준비하기'를 클릭한 상태다. 체크리스트 프레임은 하나인데 체크박스 세 개가 저마다 자기 상태를 가진다. 둘째 줄은 'toggle-switch' 배리언츠와 400×400 테스트 프레임의 가운데 부분으로, 꺼진 인스턴스와 켜진 인스턴스를 위아래로 놓았다. 셋째 줄은 'button' 배리언츠와 200×200 테스트 프레임이다. 위에서부터 default, hover, active, disabled이고 테스트 프레임에는 default 하나만 들어 있다. 체크박스와 버튼의 색과 모양은 교재에 수치가 없어 보라 계열로 정했다.

버튼의 연결은 두 개뿐인데 상태는 세 가지를 오간다.

| State | 들어가는 방법 | 돌아가는 방법 |
| --- | --- | --- |
| default | 기본 | |
| hover | default 위에 커서를 올린다 (While hovering) | 커서가 나가면 default로 돌아간다 |
| active | hover 상태에서 누르고 있는다 (While pressing) | 손을 떼면 hover로 돌아간다 |
| disabled | 연결하지 않는다 | |

체크박스와 토글 스위치는 false → true, true → false를 둘 다 연결했는데 버튼은 돌아가는 연결이 없다. 1장의 트리거 표에 답이 있다. While hovering과 While pressing은 커서가 있는 동안, 누르는 동안에만 실행되는 트리거라서 조건이 풀리면 원래 상태로 돌아간다. On click은 실행된 결과가 남기 때문에 되돌리는 연결을 따로 만들어야 한다.

교재 249~250쪽 인터랙션 모달 그림에는 프로퍼티 이름이 'Cheked'로 찍혀 있는데 본문은 'Checked'다. 254쪽의 'deafult'는 default의 오타다.

## 7장. 튀어나오는 FAB 애니메이션 만들기

FAB(Floating Action Button)는 앱에서 자주 사용되거나 중요한 동작을 강조하는 버튼이다. 보통 둥근 형태이고 디바이스의 오른쪽 하단에 항상 고정되어 표시된다. 3장의 Fixed와 5장의 Smart animate를 합쳐서 만든다.

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01~03 | `F`로 프레임 → Corner radius → 이름 → (Plugins) → 'Feather Icons'의 'plus' 아이콘을 가운데에 → 프레임 색, Stroke | 64×64, 32, 'FAB' / FFDE68, 선 두께 2 |
| 04~05 | FAB 메뉴가 될 프레임 2개 → Corner radius → 색 → 이름 → 'edit', 'share' 아이콘을 가운데에 | 48×48, 24, FF624D 'edit', 3562FF 'share', 아이콘 FFFFFF |
| 06~07 | `F` → 'iPhone 14' → 이름 → 오른쪽 하단에 'FAB' 배치 | 390×844, 'FAB – 1' / 오른쪽 간격 24, 아래쪽 간격 64 |
| 08 | 'edit'와 'share'를 FAB 위쪽으로 16씩 떨어뜨려 배열 → 셋 모두 선택 → Constraints → (Prototype) 탭의 Position | Right, Bottom / Fixed |
| 09~10 | 'FAB – 1'을 `Alt`+드래그로 복제 → 복제한 프레임의 'plus' 아이콘 Rotation | 'FAB – 2' / −45° |
| 11 | 'FAB – 1'로 돌아와 레이어 순서를 배열 → 'share'와 'edit'를 방향키로 아래로 옮겨 FAB 뒤쪽으로 숨긴다 | 위에서부터 FAB → share → edit |
| 12~13 | 'FAB – 1'의 'FAB'을 'FAB – 2' 프레임과 연결 → 반대 방향도 연결 | On click/tap, Smart animate, Gentle – 200ms |
| 14~15 | Device → 'FAB – 1'에 Flow starting point → 프레젠테이션 모드(`Ctrl+Alt+Enter`)에서 'FAB' 클릭 | iPhone 14, 플로우 'FAB' |

09단계의 TIP은 레이어 이름 규칙이다. 'FAB – 1'처럼 레이어 이름의 숫자 앞쪽에 공백이 있으면 프레임을 복제할 때 숫자도 함께 증가한다. 2장의 'Onboarding – 1'도 같은 규칙으로 지은 이름이다. 12단계 본문은 트리거를 'On click/tap'이라고 적었고 같은 쪽 그림은 'On tap'이다. 1장에서 본 대로 Device 설정에 따라 이름이 바뀌는 같은 트리거다.

![FAB – 1과 FAB – 2의 아래쪽, 그리고 부품]({{ '/assets/images/club-ecc-ux-ui/figma-p6-fab.png' | relative_url }})

위는 'FAB – 1'(왼쪽)과 'FAB – 2'(오른쪽)의 아래쪽 360px만 자른 것이고, 아래 줄은 부품이다. 왼쪽부터 FAB 기본형, edit, share, 그리고 plus를 −45° 돌린 FAB이다. 아이콘은 Feather Icons 대신 같은 모양을 선으로 그렸다. 'FAB – 1'에는 노란 버튼 하나만 보이지만 share와 edit가 없는 것이 아니라 같은 자리의 FAB 뒤에 숨어 있다. 'FAB – 2'에서는 두 메뉴가 FAB 위로 16 간격을 두고 나와 있고 +가 ×로 바뀌었다.

| 상태 | FAB – 1 | FAB – 2 |
| --- | --- | --- |
| plus 아이콘 | 0° (+) | −45° (×) |
| share·edit의 위치 | FAB 뒤쪽에 숨어 있다 | FAB 위로 16 간격을 두고 나와 있다 |
| 인터랙션 | FAB 클릭 → FAB – 2 | FAB 클릭 → FAB – 1 |

두 프레임은 5장의 Frame A·B와 같은 관계다. 'FAB', 'share', 'edit', 'plus'의 레이어 이름이 양쪽에서 같고, 달라진 것은 share·edit의 위치와 plus의 회전뿐이다. 그래서 Smart animate가 그 차이를 이어, + 버튼이 회전하고 뒤에 숨어 있던 메뉴가 위쪽으로 나타나는 것처럼 보인다. 11단계에서 레이어 순서를 FAB → share → edit로 둔 것은 숨어 있는 동안과 나오는 동안 메뉴가 FAB 뒤에 있게 하기 위해서다. 08단계의 Constraints Right·Bottom과 Position Fixed는 3장의 'button-wrap'에 한 것과 같은 조합이고, 고정되는 자리가 화면 아래쪽 끝에서 오른쪽 하단으로 바뀌었을 뿐이다.

## 8장. 자동으로 돌아가는 로딩 스피너 만들기

마지막 실습은 클릭 없이 혼자 도는 스피너다. 호 하나를 그려 네 방향으로 돌려 놓고, 배리언츠로 묶은 다음 After delay로 차례로 넘긴다.

### 스피너 도형 만들기

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01~02 | `F`로 프레임 → 이름 → 안에 프레임을 하나 더 → 이름 → `Alt+H`, `Alt+V`로 가운데 정렬 | 80×80 'spinner', 72×72 'axis' |
| 03 | `O`로 원 → 'axis' 프레임 안에 넣기 → 색 | 64×64, 0019FF |
| 04 | 원의 내부 조절점을 드래그해 호(Arc)로 → Sweep | −25% |
| 05 | Ratio → `Shift+X`로 면과 선을 전환 → Stroke의 정렬과 두께 | 100%, Center, 8 |
| 06 | `Shift+Ctrl+O` | 선을 면으로 바꾼다(Outline stroke) |
| 07 | 'spinner'를 `Alt`+드래그 | 총 4개 |
| 08~09 | 두 번째, 세 번째, 네 번째 'spinner' 안의 'axis' Rotate | −90°, 180°, 90° |
| 10 | 모든 'spinner' 선택 → Fill 패널의 '−' | 프레임 색상 제거 |

### 배리언츠와 인터랙션

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | 모든 'spinner' 선택 → 'Create component set' | 'spinner' 배리언츠 |
| 02~03 | 기본 프로퍼티 이름 → 값을 순서대로 | 'Step' / '1', '2', '3', '4' |
| 04 | `Shift+E` → 첫 번째를 두 번째와 연결, 이어서 2를 3, 3을 4, 4를 다시 1과 연결 | 1 → 2 → 3 → 4 → 1 |
| 05 | `Shift`를 누른 채 배리언츠 안쪽의 인터랙션 라인 4개를 모두 선택 | |
| 06 | 인터랙션 → 애니메이션 | After delay – 1ms, Smart animate, Linear – 200ms |
| 07 | `F`로 테스트용 프레임 → 배리언츠의 첫 번째 컴포넌트를 복제해 붙여넣기 | 200×200 |
| 08 | 'Preview'를 선택하거나 `Shift+Spacebar` | 스피너가 돌아간다 |

04단계에서 연결할 때마다 나타나는 인터랙션 팝업은 무시하고 진행하라고 TIP이 알려 준다. 05단계처럼 인터랙션을 여러 개 선택하면 모든 인터랙션 속성을 동시에 편집할 수 있기 때문이다.

![spinner 배리언츠, Test 프레임, 호를 만드는 단계]({{ '/assets/images/club-ecc-ux-ui/figma-p6-spinner.png' | relative_url }})

위 왼쪽이 Step 1~4를 묶은 'spinner' 배리언츠, 오른쪽이 Step 1 인스턴스를 넣은 200×200 'Test' 프레임, 아래 줄이 호를 만드는 03~06단계다. 원에서 Sweep −25%로 4분의 1 부채꼴이 되고, Ratio 100%에 선 두께 8을 주면 호만 남는다. 06단계에서 선을 면으로 바꾼 뒤에도 모양은 그대로다. 배리언츠 안의 네 호는 왼쪽부터 오른쪽 위, 오른쪽 아래, 왼쪽 아래, 왼쪽 위에 있다.

| spinner | axis 회전 | 호의 위치 |
| --- | --- | --- |
| Step 1 | 0° | 오른쪽 위 |
| Step 2 | −90° | 오른쪽 아래 |
| Step 3 | 180° | 왼쪽 아래 |
| Step 4 | 90° | 왼쪽 위 |

네 컴포넌트에서 다른 것은 'axis' 프레임의 회전값 하나다. 호를 직접 돌리지 않고 호를 담은 'axis'를 돌렸고, 'axis'는 02단계에서 'spinner'의 가운데에 정렬해 두었으므로 회전의 중심이 스피너의 중심과 같다. 이름이 같은 'axis'의 회전이 Step마다 90°씩 다르니, Smart animate가 그 사이를 이어 시계 방향으로 4분의 1바퀴씩 돌린다. 이징이 Linear라서 속도가 일정하고, Step 4가 다시 Step 1로 이어지므로 끝없이 돈다.

트리거도 앞의 실습과 다르다. 6장의 세 컴포넌트는 사용자가 클릭하거나 커서를 올려야 Change to가 실행됐는데, 스피너는 After delay라서 1ms가 지나면 자동으로 다음 Step으로 넘어간다. 테스트 프레임에는 Step 1 인스턴스 하나만 넣었고, 나머지 세 상태는 그 인스턴스가 스스로 바꿔 가며 보여 준다.

## 용어 정리

| 용어 | 원어 | 뜻 |
| --- | --- | --- |
| 프로토타입 | Prototype | 개발하기 이전에 사용자 경험과 유저 플로우를 테스트하고 검증할 수 있는 초기 모형. 프로토타입 모드는 `Shift+E` |
| 핫스팟 | Hotspot | 인터랙션이 실행되는 부분. 오브젝트나 프레임 자체에 설정한다 |
| 연결선 | Connection | 핫스팟과 대상 지점을 잇는 선. 선택하면 세부 옵션을 조절한다 |
| 대상 | Destination | 인터랙션의 목적지가 되는 프레임 |
| 트리거 | Trigger | 인터랙션을 실행하기 위한 사용자 행동. On click / On tap, On drag, While hovering, While pressing, After delay 등 열 가지 |
| 액션 | Action | 트리거가 실행됐을 때 상호작용하는 방식. Navigate to, Change to 등 열 가지 |
| Navigate to | | 대상으로 지정한 프레임으로 이동한다 |
| Change to | | 지정한 컴포넌트와 교체한다. 배리언츠 안에서만 설정된다 |
| After delay | | 일정 시간이 지나면 자동으로 실행되는 트리거 |
| Push | | 새로운 프레임이 기존 프레임을 밀어내며 전환되는 애니메이션. 방향을 지정한다 |
| 스마트 애니메이트 | Smart animate | 같은 이름을 가진 레이어의 위치, 크기, 색상, 불투명도 같은 변화를 인식해 자동으로 애니메이션을 만든다 |
| 이징 | Easing | 애니메이션이 전환되는 동안의 가속을 정하는 곡선. Linear, Ease in, Ease out 등 |
| 스프링 | Spring | 스프링 곡선 애니메이션. Gentle, Quick, Bouncy, Slow |
| Animate matching layers | | 화면이 전환될 때 공통 요소가 사라졌다 다시 나타나는 불필요한 애니메이션을 방지한다 |
| 온보딩 | Onboarding | 서비스를 처음 접하는 사용자에게 서비스 내용을 간략하게 소개하는 페이지 |
| 인디케이터 | Indicator | 여러 단계 가운데 현재 단계를 표시하는 요소 |
| Device / Background | | 프레젠테이션 모드에 나타나는 디바이스 목업 / 배경 색상 |
| Flow starting point | | 프로토타입 플로우의 시작점과 그 이름 |
| Present / Preview | | 새 탭의 프레젠테이션 뷰 / 작업 중인 탭 안의 미리 보기 창 |
| Scroll behavior | | (Prototype) 탭에서 스크롤을 정하는 패널. Position과 Overflow가 있다 |
| Fixed | Fixed (stay in place) | 스크롤해도 제자리에 고정되는 Position. Constraints로 고정되는 위치를 정한다 |
| Sticky | Sticky (stop at top edge) | 스크롤하다가 맨 위쪽을 지나가면 위쪽에 고정되는 Position |
| Overflow | | 프레임을 벗어나는 콘텐츠의 스크롤 방향. No scrolling, Horizontal, Vertical, Both directions |
| 인터랙티브 컴포넌트 | Interactive component | 배리언츠 안의 컴포넌트들이 서로 연결되어 인터랙션을 가지는 것 |
| FAB | Floating Action Button | 자주 사용되거나 중요한 동작을 강조하는 둥근 버튼. 디바이스의 오른쪽 하단에 고정된다 |
| Arc / Sweep / Ratio | | 원을 호로 바꾸는 속성. 채워지는 범위와 안쪽 구멍의 크기를 정한다 |
| Outline stroke | | 선을 면으로 바꾼다. `Shift+Ctrl+O` |

## 정리

1장 프로토타입 속성에서 기억할 것.

- 프로토타입은 프레임을 연결해 만든다. 연결 하나는 핫스팟, 연결선, 대상으로 이루어지고 핫스팟은 오브젝트일 수도 프레임 자체일 수도 있다
- On click과 On tap은 Device 설정에 따라 이름이 바뀌는 같은 트리거다
- While hovering은 커서가 나가면 원래대로 돌아가고, Mouse enter는 실행된 액션이 취소되지 않는다
- After delay는 최상위 프레임에서만, Change to는 배리언츠 안에서만 설정된다
- Move는 기존 프레임이 그대로 있고, Slide는 기존 프레임도 서서히 움직이고, Push는 밀어낸다
- 일반적으로 쓰는 이징은 시각적 피드백이 빠른 Ease out이고, 기본 스프링은 Gentle이다

2~4장 화면 전환과 스크롤에서 기억할 것.

- Animate matching layers는 화면이 전환될 때 버튼이나 인디케이터 같은 공통 요소가 사라졌다 다시 나타나는 것을 막는다
- 이전 화면으로 돌아가는 전환은 Push의 화살표 방향만 반대로 바꾼다
- Device는 작업한 프레임과 같은 크기로 고른다. 모바일 기기에서 확인할 때는 디바이스의 1배수 해상도와 프레임 크기를 맞춘다
- Preview는 같은 탭에서 `Shift+Spacebar`, Present는 새 탭에서 Device 목업과 함께 열린다
- Position은 스크롤되는 프레임 안의 오브젝트에, Overflow는 스크롤할 프레임 자체에 설정한다
- Fixed는 Constraints와 함께 써서 고정되는 위치를 정한다. Sticky header는 레이어 순서를 header 3, 2, 1로 둔다
- 콘텐츠가 프레임보다 커야 스크롤된다. 가로 스크롤 프레임은 양옆 마진을 고려해 너비를 줄인다

5~8장 Smart animate와 인터랙티브 컴포넌트에서 기억할 것.

- Smart animate는 두 프레임에서 레이어 이름이 같아야 동작한다. 중간 장면은 만들지 않는다
- 배리언츠 안의 컴포넌트끼리 연결하면 자동으로 Change to가 되고, 상태마다 프레임을 따로 만들 필요가 없다
- 체크박스는 Instant, 토글 스위치는 'handle'의 위치가 이어지도록 Smart animate를 쓴다
- 버튼은 default → hover에 While hovering, hover → active에 While pressing을 걸고 돌아가는 연결은 만들지 않는다. disabled에는 연결하지 않는다
- FAB은 Constraints Right·Bottom과 Position Fixed로 고정하고, 메뉴를 FAB 뒤 레이어에 숨긴 프레임과 꺼낸 프레임을 Smart animate로 잇는다
- 로딩 스피너는 'axis'의 회전만 다른 네 배리언츠를 1 → 2 → 3 → 4 → 1로 잇고 After delay 1ms, Smart animate, Linear 200ms를 준다
