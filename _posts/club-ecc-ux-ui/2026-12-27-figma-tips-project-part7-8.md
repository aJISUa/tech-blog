---
title: "[ECC UX/UI] 16주차: 실전 피그마 PART 7~8, 활용 팁과 실전 프로젝트"
date: 2026-12-27 12:00:00 +0900
series: "ECC UX/UI"
categories:
  - 동아리
tags:
  - UX
  - UI
  - Figma
  - 스타일
  - 팀 라이브러리
  - 플러그인
  - 프로토타입
excerpt: "『실전 피그마』 PART 7 '피그마 활용 팁 익히기'와 PART 8 '실전 프로젝트 다루기'를 읽었다. 섹션, 스타일, 팀 라이브러리, 플러그인, 활용 팁을 표로 정리하고, 쇼핑몰 메인 화면과 음악 앱 화면 두 예제를 Figma 파일에 책 수치대로 만들어 오토 레이아웃, 컴포넌트, 프로토타입이 한 화면에서 어떻게 함께 쓰이는지 정리했다."
toc: true
toc_sticky: true
---

ECC UX/UI 팀 16주차 스터디. 범위는 『실전 피그마』 PART 7 '피그마 활용 팁 익히기'(책 266~293쪽)와 PART 8 '실전 프로젝트 다루기'(책 294~378쪽)다. 16주차 기간은 1월 3일까지다.

15주차에 PART 6에서 프로토타입을 익혔다. 이번 주는 책의 마지막 두 PART이고 스터디의 마지막 주차다. PART 7은 프레임이 많아진 파일을 정리하고, 공유하고, 재사용하는 방법을 다루고, PART 8은 8주차의 오토 레이아웃, 9주차의 컴포넌트와 배리언츠, 15주차의 프로토타입을 한 화면 안에서 모두 쓰는 실전 예제 두 개로 되어 있다.

| PART | 장 | 제목 | 쪽 | 성격 |
| --- | --- | --- | --- | --- |
| 7 | 1장 | 캔버스 영역을 구분하는 섹션(Section) 이해하기 | 268~270 | 이론 |
| 7 | 2장 | 자주 사용하는 속성들을 스타일로 만들어 사용하기 | 271~275 | 이론과 실습 |
| 7 | 3장 | 팀 라이브러리(Team Library) 기능 알아보기 | 276~279 | 실습 |
| 7 | 4장 | 작업 효율을 높이는 필수 플러그인 살펴보기 | 280~287 | 이론과 실습 |
| 7 | 5장 | 피그마 활용 팁 10가지 | 288~293 | 이론과 실습 |
| 8 | 1장 | 쇼핑몰 메인 화면 디자인하기 | 296~334 | 실전 예제 |
| 8 | 2장 | 음악 앱 화면 디자인하기 | 335~378 | 실전 예제 |

PART 7의 다섯 장은 섹션(캔버스 정리) → 스타일(속성 재사용) → 팀 라이브러리(파일 간 공유) → 플러그인(기능 확장) → 단축키와 메뉴 팁 순서로 범위가 넓어진다. PART 8의 두 예제는 쇼핑몰 화면 1개와 음악 앱 화면 3개를 처음부터 끝까지 만든다. 실습은 Figma 파일의 'PART 7' 페이지에 섹션 01~05, 'PART 8' 페이지에 섹션 01~02로 책 수치대로 만들었고, 이 글의 캡처는 모두 그 파일에서 결과물만 내보낸 것이다. 글꼴은 앞 주차와 같이 한글은 Noto Sans KR, 영문·숫자는 Inter로 대신했다.

## PART 7 피그마 활용 팁 익히기

### 1장. 캔버스 영역을 구분하는 섹션 이해하기

교재는 섹션이 나온 배경을 이렇게 적는다.

> 프로젝트가 발전할수록 캔버스의 프레임 양이 늘어나고, 이 프레임들을 효과적으로 관리하기 위해 섹션 도구가 등장했다.

| 특징 | 내용 |
| --- | --- |
| 정의 | 피그마에서 사용할 수 있는 최상위 그룹 요소 |
| 프레임을 섹션으로 묶으면 | 프레임 라벨과 프로토타입 인터랙션이 유지된다. 그래서 유저 플로우에 따라 캔버스 영역을 구분하기 편하다 |
| 개발 전달 | 디자인이 끝난 화면을 개발팀에 넘길 때 'Mark as ready for dev' 기능으로 개발자가 확인할 프레임을 시각적으로 구분한다 |

섹션은 툴 바의 프레임 도구 확장 메뉴에서 Section(`Shift+S`)을 고른 뒤 캔버스에 드래그해 만든다. 프레임 위에 그리면 섹션이 프레임을 자동으로 감싼다. 섹션은 또 다른 섹션, 프레임, 그룹까지 모든 오브젝트를 묶을 수 있다.

| 절 | 내용 |
| --- | --- |
| 섹션 생성하기 | Section 도구(`Shift+S`)로 드래그. 교재 예는 Section 1, 1800×1244 |
| 유저 플로우별로 캔버스 영역 구분하기 | 온보딩, 회원가입, 결제 프로세스처럼 유저 플로우별로 프레임을 묶어 작업 영역을 나눈다 |
| 개발 준비 완료 상태 표시하기 | 섹션 라벨 오른쪽 또는 툴 바 가운데의 'Mark as ready for dev' 아이콘 → 초록색 `</> Ready for dev` 라벨. 라벨을 누르면 Open in Dev Mode, Remove ready status를 고른다 |
| 컴포넌트 에셋 그룹화하기 | 섹션 안에서는 프레임 라벨이 표기되는 것을 이용해 아이콘 같은 메인 컴포넌트를 섹션으로 묶는다. 인스턴스를 스왑할 때 섹션 이름으로 컴포넌트가 그룹화된다 |
| 섹션 삭제하기 | 섹션을 선택하고 그룹 해제 또는 `Ctrl+Backspace` → 내용은 유지한 채 섹션만 삭제 |

섹션 삭제에서 교재 본문은 그룹 해제 단축키를 `Ctrl+Alt+G`로 적었다. 그런데 같은 PART 289쪽의 오른쪽 클릭 메뉴 그림에서는 그 단축키(⌥⌘G)가 Frame selection이고 Ungroup은 ⌘⌫, 곧 `Ctrl+Backspace`다. 5주차 PART 3에서 정리한 단축키와도 뒤쪽이 맞는다. 이 글에서는 `Ctrl+Backspace`로 적는다.

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | 하위 섹션 'Section 1 – 온보딩'을 만들고 화면 프레임 3개를 넣는다 | Frame - 1 / 2 / 3, 280×560 |
| 02 | 각 화면의 버튼에 프로토타입 인터랙션 | On click → Navigate to 다음 프레임 |
| 03 | 개발 준비 완료 표시 | 초록 라벨 `</> Ready for dev` |
| 04 | 하위 섹션 'icon - arrows'를 만들고 24×24 메인 컴포넌트 8개를 넣는다 | chevron-left/right/up/down, arrow-left/right/up/down |
| 05 | chevron-left 인스턴스를 옆에 놓는다 | 스왑 목록이 섹션 이름으로 묶이는지 확인 |

![온보딩 섹션과 아이콘 섹션]({{ '/assets/images/club-ecc-ux-ui/figma-p7-sections.png' | relative_url }})

위쪽이 온보딩 플로우를 묶은 섹션이다. 프레임 세 개를 섹션에 넣어도 버튼에 걸어 둔 Navigate to 인터랙션은 그대로 남는다. 왼쪽 위의 초록 라벨은 교재 269쪽의 Ready for dev 표시를 같은 모양의 프레임으로 그려 넣은 것이다. 아래쪽 'icon - arrows' 섹션에는 화살표 아이콘 메인 컴포넌트 여덟 개가 들어 있다. 이렇게 묶어 두면 인스턴스의 스왑 목록에 Local components › icon - arrows라는 묶음이 생기고 그 아래에 같은 섹션의 컴포넌트가 나열된다. 섹션이 캔버스 정리뿐 아니라 컴포넌트 분류 이름으로도 쓰인다는 뜻이다.

### 2장. 자주 사용하는 속성들을 스타일로 만들어 사용하기

제품 전반에 걸쳐 반복해서 쓰는 속성은 스타일로 지정해 사용한다. 피그마에서 스타일로 만들 수 있는 속성은 Color, Text, Effect, Grid 네 종류다. 교재는 Google의 Material 3 Design Kit을 예로 든다.

| 스타일 | 교재 그림의 예 | 이름 규칙 |
| --- | --- | --- |
| Text styles | M3 › display1 - 64/76, headline4 - 24/32, subhead1 - 16/24, button - 14/20 | 이름 - 글자 크기/행간 |
| Color styles | M3 › sys › light › primary, on-primary, primary-container, secondary, tertiary | 폴더 계층(M3/sys/light) |
| Effect styles | M3 › Elevation Light › 1~5, Elevation Dark › 1~5 | 단계별 그림자 |
| Grid styles | M3 › large › Large (1440+dp) layout, medium, small | 화면 크기별 그리드 |

네 스타일은 만드는 절차가 같다. 속성이 들어 있는 패널의 'Style' 아이콘을 누르고, '+'를 누르고, Name을 입력하고, 〈Create style〉을 누른다. 다른 것은 어느 패널에서 시작하느냐뿐이다.

| 스타일 | 선택 대상 | 'Style' 아이콘 위치 | 마무리 |
| --- | --- | --- | --- |
| Color | 오브젝트 | Fill 패널(적용은 Fill·Stroke 패널 모두) | '+' → Name → Create style |
| Text | 텍스트 | Text 패널 | '+' → Name → Create style |
| Effect | 이펙트가 적용된 오브젝트 | Effects 패널 | '+' → Name → Create style |
| Grid | 그리드가 적용된 프레임 | Layout grid 패널 | '+' → Name → Create style |

교재의 컬러 스타일 예는 Fill 185FE6을 'primary-50'으로 등록하는 것이다. 컬러 스타일에 붙은 TIP은 두 가지다.

| TIP | 내용 |
| --- | --- |
| 그레이디언트·이미지 | 단색뿐 아니라 그레이디언트나 이미지도 컬러 스타일로 설정할 수 있다 |
| Description | 그 컬러 스타일을 쓰는 환경을 적어 두면 다른 작업자가 스타일을 이해하는 데 도움이 된다. 교재 예는 primary와 on-primary 조합의 명도 대비 등급(Regular text는 Level AA Pass, AAA Fail)을 적어 둔 것이다 |

텍스트 스타일로 저장되는 속성은 폰트 종류, 글자 크기, 폰트 스타일, 자간, 행간, 단락 간격, 데코레이션(밑줄, 취소선)이다. 5주차 PART 3의 아이콘 실습에서 만든 'icon grid – 24'가 그리드 스타일의 예였다.

만든 스타일은 캔버스 여백을 클릭했을 때 오른쪽 사이드 바 Design 탭의 Local styles에 모인다.

| 관리 | 방법 |
| --- | --- |
| 적용 | 오브젝트를 선택하고 Fill·Stroke 패널의 'Style' 아이콘 → Libraries에서 스타일 선택. '보기 변경' 아이콘으로 목록 형태와 그리드 형태를 바꾼다 |
| 폴더 | `Shift`로 여러 스타일을 선택 → 오른쪽 클릭 → Add new folder. 교재 예는 primary-10~98 11개를 'Primary' 폴더로 묶는다 |
| 편집 | 스타일 목록의 '스타일 편집' 아이콘 → Edit color style 창에서 이름과 속성 수정(예: primary-10, 05132E) |

편집에 붙은 TIP이 스타일을 쓰는 이유다.

> 스타일 속성을 변경하면 해당 스타일이 적용된 모든 오브젝트 속성이 동시에 변경된다.

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | 컬러 스타일 11개를 만들고 'Primary' 폴더로 묶는다 | primary-10(05132E) ~ primary-98, primary-50은 185FE6 |
| 02 | 그레이디언트 컬러 스타일 1개 | Gradient/linear-01 |
| 03 | 원형 견본 12개에 컬러 스타일 적용 | 80×80 |
| 04 | 텍스트 스타일 4개를 만들고 적용 | headline1 - 36/44, headline4 - 24/32, subhead1 - 16/24, button - 14/20 |
| 05 | 이펙트 스타일 3개를 만들고 카드에 적용 | Elevation Light/1~3 |
| 06 | 스타일만으로 버튼을 만든다 | Fill primary-50, Stroke primary-30, 텍스트 button 스타일 + primary-98 |

![컬러, 텍스트, 이펙트 스타일]({{ '/assets/images/club-ecc-ux-ui/figma-p7-styles.png' | relative_url }})

원 열두 개는 모두 Fill에 색 값이 아니라 스타일 이름이 걸려 있다. 교재에 수치가 나오는 색은 primary-50과 primary-10 두 개뿐이어서 나머지 단계의 색과 그레이디언트, 그림자 값은 교재 그림의 이름만 따르고 값은 직접 정했다. 오른쪽의 버튼은 Fill, Stroke, 텍스트가 전부 스타일로 채워져 있어서 primary-50의 색을 바꾸면 다섯 번째 원과 버튼 배경이 함께 바뀐다. 텍스트 스타일 이름의 '36/44'는 글자 크기 36, 행간 44라는 뜻이다.

### 3장. 팀 라이브러리 기능 알아보기

프로젝트 규모가 커지면 버전 관리와 핸드오프 같은 문제로 디자인 파일 하나만으로 관리하기 어려워진다. 팀 안에 디자인 파일이 여러 개라면 팀 라이브러리로 서로 다른 파일에서도 컴포넌트, 스타일, 변수를 공유한다.

| 항목 | 내용 |
| --- | --- |
| 공유 대상 | 컴포넌트, 스타일, 변수 |
| 요금제 | Professional Plan 이상 |
| 교재 용어 | 팀 라이브러리를 배포한 파일은 '디자인 라이브러리', 배포된 라이브러리를 사용하는 파일은 '디자인 파일' |

과정은 배포, 적용, 업데이트 세 단계다. 시작은 모두 왼쪽 사이드 바 Assets 패널의 'Libraries' 아이콘이다.

| 단계 | 파일 | 할 일 | 결과 |
| --- | --- | --- | --- |
| 배포 | 디자인 라이브러리 | Libraries 아이콘 → Current file의 〈Publish〉 → Publish library 모달에서 배포할 항목 선택 → 〈Publish〉 | 캔버스 아래 토스트 메시지 "Successfully published library updates" |
| 적용 | 디자인 파일 | Libraries 아이콘 → 배포된 파일명 왼쪽의 토글을 켠다 | 그 파일에서 라이브러리의 컴포넌트와 스타일을 쓸 수 있다 |
| 업데이트 | 디자인 라이브러리 | 수정하면 Assets 패널에 동그란 아이콘이 붙는다 → Libraries 아이콘 → 〈Publish 1 change〉 → 〈Publish〉 | 수정된 라이브러리 재배포 |
| 업데이트 | 디자인 파일 | 캔버스 오른쪽 하단 [Component updates available]의 〈Review〉 → 〈Update〉 또는 〈Update all〉 | 파일 안의 팀 라이브러리 요소가 모두 동시에 바뀐다 |

배포할 컴포넌트와 스타일은 Publish library 모달의 체크박스로 하나씩 고를 수 있다. 토글은 여러 개를 켤 수 있어서, 컴포넌트·색상·텍스트 스타일을 여러 파일로 나누어 배포하고 각각 따로 관리하는 방식도 가능하다. 업데이트 내역을 확인할 때는 왼쪽 하단의 버튼으로 리뷰 방식을 바꾼다.

| 리뷰 방식 | 화면 |
| --- | --- |
| Side by side | 수정 전과 수정 후를 나란히 놓는다 |
| Overlay | 수정 전후를 겹쳐서 비교한다 |

![디자인 라이브러리에서 디자인 파일로]({{ '/assets/images/club-ecc-ux-ui/figma-p7-library.png' | relative_url }})

팀 라이브러리는 실습 파일 하나 안에서 실제로 배포할 수 없어서 흐름을 그림으로 옮겼다. 위쪽이 두 파일의 관계다. 디자인 라이브러리에서 Publish하고, 디자인 파일에서 토글로 켜고, 수정이 생기면 재배포와 Review·Update를 거친다. 아래쪽은 교재 279쪽의 마지막 단계다. 디자인 파일에 놓인 버튼 인스턴스 세 개가 업데이트 전에는 파란색이고, 디자인 라이브러리에서 버튼 색을 주황으로 바꿔 재배포한 뒤 Update all을 누르면 세 개가 한꺼번에 주황으로 바뀐다. 2장의 스타일이 파일 하나 안에서 하던 일을 파일 사이로 넓힌 것이다.

### 4장. 작업 효율을 높이는 필수 플러그인 살펴보기

피그마는 자체 기능만으로도 강력하지만 플러그인을 쓰면 작업을 더 효율적으로 진행할 수 있다. 교재는 일부 플러그인이 정책에 따라 유료로 바뀔 수 있다는 점을 먼저 밝혀 둔다. 교재는 실행 방식을 '검색해서 사용하기'와 '저장해서 사용하기' 두 가지로 나누고, 저장해서 사용하기의 마지막 단계에 빠른 실행 메뉴를 덧붙인다.

| 경로 | 시작 | 특징 |
| --- | --- | --- |
| 리소스 도구 | `Shift+I` → Plugins 탭 → 'Search all plugins'에 검색 후 `Enter` → 'Run' | Recents에 최근 사용한 10개가 남는다. '커뮤니티' 아이콘으로 피그마 커뮤니티에서 탐색한다 |
| 오른쪽 클릭 메뉴 | Run 옆의 'Save' 아이콘으로 저장 → 오른쪽 클릭 → Plugins → Saved plugins | 저장한 플러그인 목록 |
| 빠른 실행 | `Ctrl+/` | 이름 일부만 입력해 바로 실행 |

플러그인에 따라 특정 오브젝트를 선택한 상태에서만 실행되는 것도 있다. 교재가 소개하는 플러그인은 열 가지다.

| 플러그인 | 분류 | 기능 | 사용 조건·옵션 |
| --- | --- | --- | --- |
| Unsplash | 이미지 | 상업적으로 이용할 수 있는 고품질 무료 이미지 | 선택 없이 클릭하면 캔버스로 불러오고, 프레임이나 사각형을 선택하고 클릭하면 그 오브젝트에 넣는다 |
| Lorem ipsum | 문자열(영문) | 의미 없이 나열된 단어·문장으로 된 더미 텍스트 | 텍스트 레이어를 선택해야 활성화. 문자·단어·문장·문단 단위. Auto-generate는 텍스트 박스 크기에 맞춰 생성 |
| 한글입숨 | 문자열(한글) | 로렘 입숨의 한글 버전 | 텍스트 소스, 생성 단위, 생성 개수, 생성 방식(덮어쓰기·이어붙이기) |
| Faker | 문자열(카테고리) | 이름, 이메일, 비밀번호, 나라 이름처럼 카테고리에 맞는 문자열 | 텍스트를 선택하고 카테고리 메뉴에서 고른다. 유사 플러그인은 Content Reel, 한글더미텍스트 |
| Mapsicle | 지도 | 지도 위에서 직접 위치를 찾은 뒤 〈Create map〉 | 크기, 스타일, Camera(Pitch·Rotation) |
| Map Maker | 지도 | 구글 맵 기반 지도. 국내 지도에서 한글이 표시된다 | 지도 위 직접 탐색 기능이 없어 주소 검색이 필요하다 |
| Blobs | 도형 | 얼룩무늬 형태의 추상 도형을 무작위로 생성 | Complexity, Uniqueness 슬라이더 → Insert |
| SkewDat | 도형 | 도형을 비스듬히 왜곡 | 오브젝트를 선택하고 실행. Horizontal·Vertical Skew → 〈Apply〉, 〈Reset〉 |
| Arc | 텍스트 | 텍스트 문자열을 둥글게 | 텍스트를 선택하고 실행. Bend Strength로 휘는 방향과 강도 |
| Arrow Auto | 플로우 | 프레임을 자동으로 연결해 플로우 생성 | 프레임들을 선택 → 〈Link〉. 프레임을 옮기면 화살표도 따라 이동한다 |

Unsplash에는 주의할 점이 하나 붙어 있다. 고화질 이미지를 많이 쓰면 파일 리소스가 커지므로 Downsize처럼 이미지 용량을 낮추는 플러그인을 함께 쓰면 파일 용량을 관리하는 데 도움이 된다. Lorem ipsum의 Settings에는 문자열 카테고리를 바꾸는 Change library, 시작을 항상 Lorem ipsum으로 두는 옵션, 생성 후 플러그인을 자동으로 닫는 옵션이 있다.

![SkewDat, Arrow Auto, Lorem ipsum의 결과]({{ '/assets/images/club-ecc-ux-ui/figma-p7-plugins.png' | relative_url }})

실습 파일에서는 플러그인을 실행하는 대신 교재 그림과 같은 결과를 직접 만들어 두었다. 왼쪽은 SkewDat의 교재 예인 Horizontal Skew −25°를 140×140 사각형에 적용한 모양이고, 가운데는 Arrow Auto가 Frame A와 Frame B 사이에 그려 주는 화살표, 오른쪽은 Lorem ipsum의 Auto-generate가 320×400 텍스트 박스를 채운 모습이다. 이 가운데 Unsplash와 Lorem ipsum은 PART 8의 두 예제에서 이미지와 문구를 채울 때 다시 쓰인다.

### 5장. 피그마 활용 팁 10가지

장 제목은 '10가지'인데 본문의 항목은 12개다. 조작이 대부분 단축키 하나라서 표로 모았다.

| # | 팁 | 조작 | 결과 |
| --- | --- | --- | --- |
| 1 | 속성 복사, 붙여넣기 | 오브젝트 선택 → `Ctrl+Alt+C` → 다른 오브젝트 선택 → `Ctrl+V` | 색상, 투명도, 이펙트 등 여러 속성이 한 번에 적용된다 |
| 2 | Deep select | `Ctrl`+클릭 / `Ctrl`+마우스 오른쪽 클릭 | 겹친 레이어의 최하위 요소 선택 / 커서 위치의 모든 레이어 목록(잠긴 레이어 포함) |
| 3 | 섬네일 설정 | 프레임 선택 → 오른쪽 클릭 → Set as thumbnail | 프로젝트에서 보이는 파일의 섬네일이 된다 |
| 4 | 오브젝트 간격 확인 | 오브젝트 선택 → `Alt` / `Alt`+`Ctrl` | 커서가 놓인 오브젝트와의 거리 / 최하위 오브젝트와의 거리 |
| 5 | 부모-자식 레이어 전환 | `Enter` / `Shift+Enter` 또는 `\` | 자식 레이어 모두 선택 / 부모 레이어로 이동 |
| 6 | 모든 레이어 닫기 | `Alt+L` | 열려 있는 레이어를 모두 닫는다 |
| 7 | 프레임 URL 공유 | 오른쪽 클릭 → Copy/Paste as → Copy link 또는 `Ctrl+L` | 그 프레임에 포커싱된 링크가 복사된다 |
| 8 | 숫자 목록 적용 취소 | '1.'이나 '1)' 뒤에 `Spacebar`를 누른 직후 `Ctrl+Z` | 자동으로 적용된 숫자 목록이 풀리고 문자열은 그대로 남는다 |
| 9 | 마지막으로 닫은 탭 열기 | `Ctrl+Alt+T` | `Ctrl+W`로 닫은 파일 탭이 다시 열린다 |
| 10 | 새로 고침 | 파일 탭 오른쪽 클릭 → Reload Tab | 피그마를 껐다 켜지 않고 파일을 최신화한다 |
| 11 | 대체하여 붙여넣기 | 새 오브젝트 복사 → 바꿀 오브젝트 선택 → 오른쪽 클릭 → Paste to replace | 선택한 오브젝트가 복사한 오브젝트로 교체된다 |
| 12 | 스타일 유지하며 텍스트만 붙여넣기 | 텍스트를 블럭으로 지정 → `Ctrl+Shift+V` | 지정된 텍스트 스타일은 그대로이고 내용만 바뀐다 |

팁마다 붙은 세부 내용은 다음과 같다.

| 팁 | 세부 내용 |
| --- | --- |
| 속성 복사 | Fill, Stroke, Effects 패널은 왼쪽 끝부분을 선택하면 그 속성만 선택된다. 그 상태에서 `Ctrl+Alt+C`를 누르면 단일 속성만 복사된다. 이때 Stroke는 선 굵기나 고급 설정이 빠진 색상 속성만 복사된다 |
| 섬네일 | 섬네일 비율은 1.6:1이고 1,200×720 프레임을 쓰면 더 정확한 비율이 된다고 한다 |
| 부모-자식 전환 | 오토 레이아웃의 크기 변경이나 프로토타입 인터랙션 설정처럼 여러 오브젝트를 한 번에 선택해야 할 때 편하다 |
| 모든 레이어 닫기 | 반대로 모두 여는 기능은 따로 없다. 전체 선택(`Ctrl+A`) 후 `Enter`를 여러 번 눌러 연다 |
| 프레임 URL | 피그마는 웹 기반이라 모든 파일, 페이지, 프레임에 고유한 URL이 있다 |
| 새로 고침 | 폰트를 새로 설치했거나 버전 업데이트, 오류로 피그마를 껐다 켜야 할 때 쓴다. 5주차 PART 1의 로컬 폰트 TIP에 나온 Reload tab과 같은 기능이다 |
| 대체하여 붙여넣기 | 새 오브젝트의 위치는 기존 오브젝트의 왼쪽 상단 위치와 같게 놓인다 |

1,200×720은 계산하면 1.67:1이어서 교재가 적은 1.6:1과 정확히 맞지는 않는다. 붙여넣기가 세 가지나 나오므로 따로 비교해 둔다.

| 기능 | 조작 | 붙는 것 | 유지되는 것 |
| --- | --- | --- | --- |
| 속성 붙여넣기 | `Ctrl+Alt+C` → `Ctrl+V` | 복사한 오브젝트의 속성 | 붙여넣는 오브젝트의 형태 |
| 대체하여 붙여넣기 | Paste to replace | 복사한 오브젝트 전체 | 기존 오브젝트의 왼쪽 상단 위치 |
| 텍스트만 붙여넣기 | `Ctrl+Shift+V` | 복사한 텍스트 내용 | 기존 텍스트 스타일 |

| 단계 | 팁 | 할 일 | 수치·설정 |
| --- | --- | --- | --- |
| 01 | 1 | 원본 사각형의 속성을 원에 복사 | 원본 120×120, Fill FFF84E, Stroke 000000 Inside 12, Drop shadow |
| 02 | 11 | 회색 사각형을 Button으로 교체 | 300×130, D9D9D9 → 5B45C9 |
| 03 | 5 | Check-list 오토 레이아웃 | Check-list › Check List, item-wrap › item 인스턴스 4개 |
| 04 | 12 | 텍스트 스타일을 둔 채 내용만 교체 | headline4 스타일 'Text Style' → 'Product Designer' |

![속성 복사, 대체하여 붙여넣기, 부모-자식 전환, 텍스트만 붙여넣기]({{ '/assets/images/club-ecc-ux-ui/figma-p7-tips-paste.png' | relative_url }})

왼쪽 위는 속성 복사다. 노란 사각형의 Fill과 검은 Stroke, 그림자가 보라색 원에 붙어 세 번째 원이 되었다. 형태는 원 그대로이고 속성만 바뀐다. 오른쪽 위는 대체하여 붙여넣기다. 빨간 점이 왼쪽 상단 기준점이고, 회색 사각형 자리에 들어간 Button의 왼쪽 상단이 같은 점에 놓인다. 왼쪽 아래 Check-list는 item-wrap을 선택하고 `Enter`를 누르면 item 네 개가 한꺼번에 선택되는 구조다. 오른쪽 아래는 굵은 제목 스타일이 걸린 'Text Style'에 다른 서식의 'Product Designer'를 `Ctrl+Shift+V`로 붙여넣은 결과로, 글자 모양은 그대로이고 내용만 바뀌었다.

![Deep select와 오브젝트 간격 확인]({{ '/assets/images/club-ecc-ux-ui/figma-p7-tips-select.png' | relative_url }})

위쪽은 교재의 날짜 선택기 예다. 그냥 클릭하면 최상위인 Date Picker 전체가 선택되고, `Ctrl`+클릭은 가장 안쪽의 날짜 텍스트 '12'를 바로 잡는다. `Ctrl`+마우스 오른쪽 클릭은 커서 아래에 겹쳐 있는 레이어를 위에서부터 모두 나열한다. 아래쪽은 간격 확인 세 가지다. 텍스트를 선택하고 `Alt`를 누르면 부모 프레임까지의 거리(위아래 12, 좌우 44)가 나오고, `Alt`를 누른 채 커서를 옮기면 대상이 오른쪽 아이콘으로 바뀌어 간격 4가 나온다. `Alt`+`Ctrl`은 아이콘 프레임이 아니라 그 안의 벡터까지의 거리를 잰다.

## PART 8 실전 프로젝트 다루기

PART 8은 예제 두 개를 처음부터 끝까지 따라 만든다. 두 예제는 쓰는 기능이 겹치면서도 조금씩 다르다.

| 항목 | 1장 쇼핑몰 메인 화면 | 2장 음악 앱 화면 |
| --- | --- | --- |
| 화면 수 | 1개(Main page) | 3개(Music – 1, Player, Music – 2)와 Music – 1 복제본 |
| 배경 | 흰색, 섹션 사이는 회색(F4F4F4) | 어두운 그레이디언트 |
| 텍스트 위계 | 검정 텍스트의 크기와 굵기 | 흰 텍스트의 레이어 불투명도(60%, 50%, 30%) |
| 컴포넌트 관리 | 같은 페이지의 Icons 섹션 | 별도의 Masters 페이지 |
| 대표 프로퍼티 | Variant(Selected, Step), Instance swap, Text | Variant(Menu) |
| 스크롤 | 탭 메뉴와 추천상품은 가로, 화면은 세로 | 추천 플레이 리스트는 가로, 화면은 세로 |
| 고정(Fixed) | navigation-bar, category-list, tab-bar | now-playing, tab-bar, Player |
| 인터랙션 | 배너 자동 순환(After delay, Change to) | 화면 등장(Smart animate), Back, 화면 전환(Push) |
| 플러그인 | Material Symbols, Unsplash | Material Symbols, Unsplash, Lorem ipsum, Music Data |

교재는 텍스트 설정을 '크기 16, 자간 24'처럼 적는데, 교재 캡처의 Text 패널을 보면 이 값이 들어간 칸은 Line height(줄 높이)다. 16px짜리 '메뉴' 텍스트 상자가 28×24로 표시되는 것도 줄 높이가 24이기 때문이다. 이 글의 표에서는 '줄 높이'로 적는다. 실습 파일에서는 아이콘과 이미지, 음악 데이터를 불러오는 플러그인을 쓰지 않았다. 아이콘은 같은 이름의 24×24 벡터를 그려 컴포넌트로 만들었고, 이미지는 색과 도형으로 그린 그림으로, 문구는 교재 완성 화면의 데이터를 입력해 대신했다.

### 1장. 쇼핑몰 메인 화면 디자인하기

다양한 상품과 메뉴를 가진 쇼핑몰의 메인 페이지다. 가로 스크롤이 되는 탭 메뉴, 자동으로 순환하는 배너, 상품 카드, 탭 바를 차례로 만든다. 완성 화면은 위에서 아래로 여섯 부분이다.

| 순서 | 레이어 | 크기 | 역할 | 고정 |
| --- | --- | --- | --- | --- |
| 1 | navigation-bar | 390×56 | 로고 'Figma Shop'과 알림·장바구니 아이콘 | Fixed |
| 2 | category-list | 390×48 | 가로 스크롤 탭 메뉴 | Fixed |
| 3 | banner | 390×200 | 자동 순환 배너와 인디케이터 | |
| 4 | contents › product-section-1 | 390×Hug | '추천상품' 세로형 카드, 가로 스크롤 | |
| 5 | contents › product-section-2 | 390×Hug | '인기상품' 가로형 카드 목록 | |
| 6 | tab-bar | 390×80 | 홈, 검색, 찜, 카테고리, 내 정보 | Fixed |

#### 내비게이션 바와 카테고리 탭 메뉴

내비게이션 바는 화면 위쪽에 있으면서 사용자의 현재 위치를 보여 주고 계층 구조를 탐색하기 쉽게 돕는 컴포넌트다. iOS에서는 내비게이션 바(Navigation bars), 안드로이드에서는 탑 앱 바(Top app bar)라고 부른다.

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | `F`로 프레임 → `Ctrl+R`로 이름 | 390×56, 'navigation-bar' |
| 02 | `T`로 'Figma Shop' → `Alt+V`로 세로 가운데 → 왼쪽에서 16 | Pretendard ExtraBold, 크기 16, 줄 높이 24 |
| 03 | 리소스 도구(`Shift+I`) → Plugins 탭 → 'Material symbols' 실행 → 'bell', 'bag' 검색 | Rounded, Weight 400, Fill Off, Grade Normal, Optical size 24dp |
| 04 | 불러온 아이콘을 모두 선택 → 'Create component' 옆 확장 아이콘 → Create multiple components | notifications, local_mall |
| 05 | 각 아이콘의 'Bounding box'를 지우고 벡터 레이어 이름을 'Vector'로 통일 | |
| 06 | 섹션이나 프레임을 만들어 아이콘 메인 컴포넌트를 넣는다 | 'Icons' |
| 07 | 아이콘 두 개를 복사해 navigation-bar에 배치 | 아이콘 사이 16, 오른쪽 끝 16 |
| 08 | Constraints 설정 | 로고는 Left·Center, 아이콘은 Right·Center |
| 09 | `F` → iPhone 14 프레임 → navigation-bar를 가운데 상단에 배치 | 390×844, 'Main page' |

Material symbols는 구글이 제공하는 아이콘 플러그인이다. 이 플러그인으로 불러온 아이콘은 'Bounding box' 도형에 마스크가 걸린 채 들어온다. 05단계의 이유는 TIP에 있다. 아이콘 컴포넌트의 레이어 이름을 통일해 두면 컴포넌트를 스왑해도 아이콘 색상이 그대로 유지된다.

탭 메뉴는 쇼핑몰 상단에서 상품군을 구분한다. 상품군이 많을수록 메뉴 수가 늘어나므로 가로 스크롤을 지원한다.

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | `T`로 '메뉴' 입력 | Pretendard Bold, 크기 16, 줄 높이 24 |
| 02 | `Shift+A` → 패딩 → 이름 → Stroke '+' → Strokes per side를 Bottom으로 | H 4, V 12, 'menu-item', 000000 Inside 두께 2 |
| 03 | menu-item을 선택한 채 `Shift+A` 한 번 더 → 패딩 → 이름 | H 12, V 0, 'menu-item-wrap' |
| 04 | menu-item-wrap을 `Alt`+드래그로 복제 → 복제본의 Stroke 제거 → 텍스트 스타일 변경 | Medium |
| 05 | 둘을 선택 → 'Create component' 확장 → Create component set | 'menu-item-wrap' 배리언츠 |
| 06 | 기본 프로퍼티 이름을 바꾸고 값을 지정 | 'Selected', 밑줄 있는 쪽 true, 없는 쪽 false |
| 07 | 선택된 메뉴 1개와 선택되지 않은 메뉴들을 한 줄로 나열 → `Shift+A` → 이름 | 간격 0, H 16, V 0, 'tab-menu' |
| 08 | 메뉴를 `Ctrl+D`로 복제하고 라벨 변경 | 홈, 베스트, 이벤트, 디지털/가전, 의류, 생활/건강, 스포츠/레저, 가구/인테리어, 식품, 기타 |
| 09 | `F`로 프레임 → Stroke '+' → Strokes per side Bottom | 390×48, 'category-list', EAEAEA 두께 1 |
| 10 | tab-menu를 category-list 안에 넣고 `Alt+A`, `Alt+V` | 왼쪽, 세로 가운데 |
| 11 | `Shift+E`로 프로토타입 모드 → category-list의 Scroll behavior | Overflow Horizontal |

menu-item과 menu-item-wrap을 두 겹으로 나눈 것은 밑줄과 메뉴 간격을 따로 다루기 위해서다. 밑줄은 안쪽 프레임의 Bottom Stroke라서 글자 폭에 좌우 패딩 4를 더한 만큼만 그어지고, 메뉴 사이의 거리는 바깥 프레임의 패딩 12가 만든다. Strokes per side는 프레임의 한 변에만 외곽선을 긋는 옵션으로, 이 예제에서는 밑줄과 구분선에 계속 쓰인다. Scroll behavior의 Overflow에는 No scrolling, Horizontal, Vertical, Both directions 네 가지가 있다.

![쇼핑몰 화면의 컴포넌트]({{ '/assets/images/club-ecc-ux-ui/figma-p8-shop-components.png' | relative_url }})

1장에서 만드는 컴포넌트를 한데 모은 것이다. 왼쪽 위는 Icons에 모아 둔 아이콘 일곱 개이고, 그 아래 점선 상자가 menu-item-wrap 배리언츠다. 왼쪽이 Selected = true(Bold와 밑줄), 오른쪽이 false(Medium, 밑줄 없음)이고, 옆의 tab-menu는 이 둘을 한 줄로 늘어놓은 것이다. 나머지인 세로형 상품 카드, header, 가로형 상품 카드, segment, tab-bar는 아래 절에서 차례로 만든다.

#### 자동 슬라이드 배너

배너 영역은 광고와 이벤트 안내를 위한 공간이다. 예제의 이미지는 세 장이다. 교재는 일반적인 프로토타입 기능으로는 1 → 2 → 3 다음에 다시 1로 순환하는 것이 불가능하지만 약간의 속임수를 쓰면 무한하게 순환하도록 만들 수 있다고 설명한다.

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | `R`로 사각형을 만들고 복제해 4개 | 390×200, 'img A'~'img D'. A와 D는 빨간색, B는 노란색, C는 파란색 |
| 02 | img A·B를 복제 → `Shift+A` → 이름 | 간격 0, 'img-slide'(첫 번째) |
| 03 | img A·B·C / img B·C·D / img C·D도 같은 방법으로 | 'img-slide' 두 번째, 세 번째, 네 번째 |
| 04 | `F`로 프레임을 만들어 4개로 복제 → 각 img-slide를 순서대로 붙여넣고 가운데에 img A~D가 보이도록 정렬 | 390×200, 'banner' |
| 05 | `O`로 원 3개 → `Shift+A` → 이름 | 8×8 'dot', FFFFFF 30%, 간격 8, 'indicator' |
| 06 | indicator를 각 banner의 가운데 하단에 붙여넣고 해당 순서의 dot을 100%로 | 네 번째는 첫 번째의 indicator를 복제 |
| 07 | banner 4개를 선택 → Create component set → 프로퍼티 이름과 값 | 'Step', 1~4 |
| 08 | `Shift+E` → 1 → 2, 2 → 3, 3 → 4 연결 | After delay 3000ms, Change to, Smart animate, Slow – 600ms |
| 09 | 4 → 1 연결 | After delay 1ms, Instant |
| 10 | banner를 Main page의 category-list 아래에 배치 → `Shift+Spacebar`로 [Preview] | 순환하는지 확인 |

03단계에는 확인할 점이 붙어 있다. img-slide 네 개는 이름이 모두 같아야 하고, 색 대신 이미지를 써도 되지만 img A와 img D는 같은 색이거나 같은 이미지여야 한다.

| banner | 안의 img-slide | 보이는 이미지 | 인디케이터 |
| --- | --- | --- | --- |
| Step 1 | A B | A | 첫 번째 dot |
| Step 2 | A B C | B | 두 번째 dot |
| Step 3 | B C D | C | 세 번째 dot |
| Step 4 | C D | D(A와 같음) | 첫 번째 dot |

![banner 배리언츠와 img-slide 네 가지]({{ '/assets/images/club-ecc-ux-ui/figma-p8-shop-banner.png' | relative_url }})

오른쪽이 속임수의 재료인 img-slide 네 개이고, 왼쪽이 그것을 넣어 만든 banner 배리언츠 Step 1~4다. Smart animate는 이름이 같은 레이어를 찾아 위치 차이를 움직임으로 보여 주므로, Step이 바뀔 때마다 img-slide가 한 칸씩 옆으로 밀리는 것처럼 보인다. 세 번째 다음에 바로 첫 번째로 연결하면 슬라이드가 반대 방향으로 되감기듯 움직이게 된다. 그래서 첫 번째와 똑같이 생긴 네 번째를 하나 더 두고, 거기까지는 같은 방향으로 민 다음 네 번째에서 첫 번째로는 1ms 뒤에 Instant로 바꿔 끼운다. 두 화면이 같아서 바뀐 것이 보이지 않는다. 교재 TIP의 표현대로 슬라이드 배너 3개가 3초 간격으로 무한하게 순환하는 것처럼 보이게 된다.

#### 상품 카드 두 가지

상품 카드는 같은 형태가 계속 반복되므로 컴포넌트로 만들어 쓰는 것이 일반적이다. 이름의 v는 Vertical, h는 Horizontal이다. 먼저 세로형이다.

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | `R`로 사각형 → Corner radius → 이름 | 160×160, 8, 'img' |
| 02 | 상품명, 가격, 가격 단위 텍스트 | 상품명 Medium 14·20, 89,000 Bold 18·24, 원 Medium 16·24 |
| 03 | 가격과 단위 → `Shift+A` | 간격 2, 'price' |
| 04 | 상품명과 price → `Shift+A` | 간격 4, 'product-info' |
| 05 | img와 product-info → `Shift+A` | 간격 8, 'product-card-v' |
| 06 | product-info와 상품명의 Horizontal resizing | Fill container |
| 07 | 상품명 → Type settings → Truncate text → Max lines | 2 |
| 08 | product-card-v → 'Create component' → 복제 → 모두 `Shift+A` | 'cards', 간격 12, 패딩 16 |
| 09 | `T`로 'Title' → `Shift+A` → Individual padding → 'Create component' | Bold 20·24, 위·좌우 16, 아래 0, 'header' |
| 10 | header와 cards → `Shift+A` → Fill | 간격 0, 'product-section-1', FFFFFF |
| 11 | cards의 너비를 줄이고 Clip content 체크 → Scroll behavior | 너비 390, Overflow Horizontal |
| 12 | Main page의 banner 아래에 배치하고 타이틀 변경 | '추천상품' |

가로형은 브랜드 텍스트가 하나 더 있고 방향이 다르다.

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | `R`로 사각형 → Corner radius → 이름 | 80×80, 8, 'img' |
| 02 | 브랜드, 상품명, 가격, 가격 단위 텍스트 | 브랜드 Semibold 12·16, 상품명 Medium 14·20, 199,000 Bold 18·24, 원 Medium 16·24 |
| 03 | 브랜드와 상품명 → `Shift+A` / 가격과 단위 → `Shift+A` | 간격 2 'text-wrap' / 간격 2 'price' |
| 04 | text-wrap과 price → `Shift+A` → img와 함께 `Shift+A` | 간격 8 'product-info' → 간격 12 'product-card-h' |
| 05 | product-card-h의 패딩, Fill, Stroke | 16, FFFFFF, EAEAEA Bottom |
| 06 | product-info, text-wrap, 상품명의 Horizontal resizing | Fill container |
| 07 | 상품명 → Truncate text → Max lines | 1 |
| 08 | 'Create component' → 복제 → 모두 `Shift+A` | 'cards', 간격 0 |
| 09 | header를 복제해 위에 놓고 함께 `Shift+A` → Fill | '인기상품', 간격 0, 'product-section-2', FFFFFF |
| 10 | product-section-1과 product-section-2 → `Shift+A` → Fill | 간격 8, F4F4F4, 'contents' |

| 비교 | product-card-v | product-card-h |
| --- | --- | --- |
| 방향 | 세로(img 위, 정보 아래) | 가로(img 왼쪽, 정보 오른쪽) |
| img | 160×160 | 80×80 |
| 텍스트 | 상품명, 가격 | 브랜드, 상품명, 가격 |
| Truncate | Max lines 2 | Max lines 1 |
| 배경·선 | 없음 | FFFFFF, Bottom EAEAEA |
| cards 배열 | 가로, 간격 12, 패딩 16, 가로 스크롤 | 세로, 간격 0 |

두 카드에서 반복되는 것은 8주차 PART 4의 프로필 카드에서 쓴 방법이다. 텍스트를 감싼 프레임과 텍스트를 모두 Fill container로 두고 Truncate text와 Max lines로 줄 수를 제한한다. 가로 스크롤도 순서가 같다. 내용보다 좁게 프레임 너비를 줄이고, Clip content로 넘치는 부분을 숨기고, Overflow를 Horizontal로 둔다. 마지막 10단계에서 contents의 간격 8과 배경 F4F4F4가 만나 흰 섹션 두 개 사이에 회색 띠가 생긴다. 구분선을 따로 그리지 않고 간격과 배경색만으로 섹션을 나눈 것이다.

#### 탭 바와 포지션 설정

탭 바는 화면 최하단에 있으면서 사용자가 서비스를 전체적으로 탐색하기 쉽게 돕는 컴포넌트다. iOS에서는 탭 바(Tab bars), 안드로이드에서는 내비게이션 바(Navigation bar)라고 부른다. '내비게이션 바'라는 이름이 iOS에서는 상단, 안드로이드에서는 하단 컴포넌트를 가리키는 셈이다.

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | Material symbols에서 Fill을 'On'으로 두고 'home'을 불러온다 | 면 스타일 |
| 02 | Fill을 'Off'로 되돌리고 'search', 'heart', 'menu', 'user'를 검색해 불러온다 | search, favorite, list, account_circle |
| 03 | Create multiple components → Bounding box 삭제, 벡터 이름 'Vector' 통일 → Icons에 추가 | |
| 04 | `F`로 프레임 → 이름 → home 아이콘을 넣고 가운데 정렬, 위에서 12 | 64×80, 'segment' |
| 05 | `T`로 '메뉴' | Pretendard Medium, 크기 12, 줄 높이 16 |
| 06 | segment → 'Create component' | 메인 컴포넌트 |
| 07 | home 아이콘 선택 → Component 패널에서 Instance swap 프로퍼티 추가 | Name 'Icon', Preferred values에 search, favorite, list, account_circle |
| 08 | '메뉴' 텍스트 선택 → Text 패널의 'Create property' 아이콘 | Name 'Label' |
| 09 | segment를 복사해 5개 → 프로퍼티로 아이콘과 라벨 변경 | 홈, 검색, 찜, 카테고리, 내정보 |
| 10 | 모두 선택 → `Shift+A` → 이름 → Stroke '+' → Strokes per side | 'tab-bar', EAEAEA, Top |
| 11 | tab-bar 선택 → `Enter`로 세그먼트 전체 선택 → Horizontal resizing | Fill container |
| 12 | tab-bar 너비 변경 | 390. 세그먼트가 균등하게 늘어난다 |
| 13 | Main page에 넣고 `Alt+H`, `Alt+S` | 가운데 하단. Constraints가 Left and right·Bottom으로 바뀐다 |

segment 컴포넌트 하나에 프로퍼티 두 개를 붙여 탭 다섯 개를 만든다. 9주차 PART 5에서 배운 컴포넌트 프로퍼티가 그대로 쓰인다.

| 프로퍼티 | 종류 | 연결 대상 | 값 |
| --- | --- | --- | --- |
| Icon | Instance swap | home 아이콘 인스턴스 | 기본 home. Preferred values로 나머지 넷 |
| Label | Text | '메뉴' 텍스트 | 기본 '메뉴' |

11단계의 `Enter`는 PART 7의 다섯 번째 팁이다. 세그먼트 다섯 개를 한꺼번에 Fill container로 바꿔 두었기 때문에 12단계에서 tab-bar 너비를 320에서 390으로 늘려도 다섯 칸이 같은 폭으로 나뉜다.

마지막은 포지션이다.

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | navigation-bar, category-list, tab-bar 선택 → Prototype 탭의 Scroll behavior | Position Fixed |
| 02 | Main page 선택 → `Shift+Spacebar` | [Preview]에서 확인 |
| 03 | 인터랙션이 정상이면 Unsplash 플러그인으로 이미지를 채운다 | 완성 |

교재가 Preview에서 확인하라고 한 것은 네 가지다. 카테고리 탭 메뉴가 가로로 스크롤되는지, 배너가 자동으로 슬라이드되는지, 추천 상품 영역이 가로로 스크롤되는지, 세로로 스크롤했을 때 내비게이션 바와 카테고리 목록은 위쪽에, 탭 바는 아래쪽에 고정되는지다.

![쇼핑몰 메인 화면과 세로로 스크롤한 상태]({{ '/assets/images/club-ecc-ux-ui/figma-p8-shop-main.png' | relative_url }})

왼쪽이 완성한 Main page이고 오른쪽이 세로로 스크롤한 상태다. 탭 메뉴는 '의류'에서 잘려 있고 추천상품의 세 번째 카드도 가장자리만 보인다. 두 곳 모두 오른쪽으로 내용이 더 있다는 표시이고 Overflow Horizontal을 걸어 둔 자리다. 추천상품과 인기상품 사이의 옅은 회색 띠가 contents의 간격 8이다. 오른쪽 화면에서는 인기상품 카드가 위로 올라가는 동안에도 Figma Shop 로고 줄과 탭 메뉴, 아래 탭 바가 제자리에 있다. Position을 Fixed로 바꾼 세 레이어다. 탭 바 라벨은 교재 16단계 본문이 '내정보', 완성 화면 그림이 '내 정보'로 서로 달라서 완성 화면 쪽을 따랐다.

### 2장. 음악 앱 화면 디자인하기

어두운 그레이디언트 배경 위에 흰 텍스트를 기본으로 하고 레이어 불투명도로 위계를 만드는 음악 앱이다. 화면은 세 개다.

| 화면 | 크기 | 구성 | 역할 |
| --- | --- | --- | --- |
| Music – 1 | 390×844 | navigation-bar, recommended-section, Top 100, now-playing, tab-bar | 홈 |
| Player | 390×780 | header(expand_more), contents(Art, music-info, play-info, control) | 재생 중인 음악 정보 |
| Music – 2 | 390×844 | search-bar, popular-section, album-section, now-playing, tab-bar | 검색 |

#### 아이콘과 Masters 페이지

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | Material symbols에서 아이콘 타입을 Rounded로 두고 불러온다 | search, home, person, notifications, favorite, chevron_right, expand_more |
| 02 | Fill을 'On'으로 바꿔 채워진 형태로 불러온다 | play_arrow, fast_rewind, fast_forward, repeat |
| 03 | 섹션 도구(`Shift+S`)로 섹션을 만들고 아이콘을 넣은 뒤 Create multiple components | 'Icon' |
| 04 | Icon 섹션의 Selection colors / 안쪽 아이콘 전체의 Selection colors | 1C1B1F / FFFFFF |
| 05 | 각 아이콘의 Bounding box 삭제, 벡터 레이어 이름 'Vector' 통일 | |
| 06 | Pages 패널 '+'로 새 페이지 → 캔버스 색 변경 → Icon 섹션을 `Ctrl+X`, `Ctrl+V`로 옮긴다 | 기본 페이지 'Design', 새 페이지 'Masters', 111111 |

쇼핑몰 예제에서는 아이콘 컴포넌트를 같은 페이지의 Icons에 두었는데, 여기서는 페이지를 따로 만든다. 이유는 TIP에 있다.

> 메인 컴포넌트를 디자인에 직접 사용하면 메인 컴포넌트와 인스턴스가 잘 구분되지 않는다. 메인 컴포넌트를 수정해 인스턴스 전체가 의도치 않게 수정되는 실수를 방지하고 메인 컴포넌트를 쉽게 찾을 수 있도록 별도 페이지에서 관리하는 것이 좋다.

이후 만드는 music-list-item, tab-bar, now-playing, album-card도 모두 Masters 페이지에 두고, Design 페이지에서는 리소스 도구(`Shift+I`)의 Components 탭에서 이름으로 찾아 인스턴스를 꺼내 쓴다. Selection colors는 선택 영역 안에 쓰인 색을 모아 보여 주고 한 번에 바꾸는 패널이다. 아이콘 열한 개를 하나씩 고르지 않고 한 번에 흰색으로 바꾼다.

#### 홈 화면

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | `F` → iPhone 14 → Fill의 페인트 유형을 Gradient로 | 390×844, 'Music – 1', Linear, 1B3D96 → 592A94 |
| 02 | `T`로 'Figma Music' → Masters의 notifications 아이콘을 복사해 붙여넣기 | Pretendard Bold, 크기 24, 줄 높이 32 |
| 03 | 둘을 선택 → `Shift+A` → 간격·패딩 → 이름 → 너비 | 간격 Auto, 패딩 16, 'navigation-bar', 390 |
| 04 | `T`로 '추천 플레이 리스트' | Bold, 크기 20, 줄 높이 24 |
| 05 | `F`로 프레임 → 색 → Corner radius → 안에 제목 텍스트를 왼쪽 하단 16에 놓고 Constraints | 240×160, 'img', 000000, 16, Left·Bottom |
| 06 | img를 복제 → 모두 `Shift+A` → 이름 → 너비 | 간격 12, 'img-wrap', 342 |
| 07 | 제목과 img-wrap → `Shift+A` → 간격·패딩 → 이름 | 16, 24, 'recommended-section' |
| 08 | `T`로 'Top 100' → `R`로 사각형 → 이름 | 64×64, Corner radius 12, 'Art' |
| 09 | 'Title', 'Artist' 텍스트 → Artist의 레이어 불투명도 | Title Bold 16·24, Artist Regular 14·20, 60% |
| 10 | Title과 Artist → `Shift+A` / Art와 함께 `Shift+A` / chevron_right와 함께 `Shift+A` | 간격 0 'text' / 간격 12 'music-info' / 'music-list-item', Fixed 342, 간격 16 |
| 11 | music-info, text, Title의 Horizontal resizing → Title의 Truncate text | Fill container, Max lines 1 |
| 12 | music-list-item → 'Create component' → `Ctrl+X`로 Masters에 옮긴다 | |
| 13 | Design 페이지에서 인스턴스를 꺼내 여러 개 복사 → `Shift+A` | 간격 8, 'music-list' |
| 14 | 'Top 100'과 music-list → 오토 레이아웃 | 간격 16, 패딩 24 |

03단계의 간격 Auto는 첫 요소와 마지막 요소를 양 끝에 붙이는 설정이다. 8주차에 Spacing mode의 Space between으로 배운 것과 같은 동작으로, 로고는 왼쪽에, 알림 아이콘은 오른쪽에 놓인다. 11단계는 Fill container를 바깥에서 안쪽으로 세 번 건다. music-info가 chevron 앞까지 남은 폭을 차지하고, text가 Art 오른쪽 남은 폭을 차지하고, 마지막으로 Title이 그 폭 안에서 한 줄로 잘린다.

데이터는 플러그인 세 개로 채운다.

| 대상 | 플러그인 | 설정 |
| --- | --- | --- |
| recommended-section의 img | Unsplash | 이미지 삽입 |
| img 안의 텍스트 | Lorem ipsum | '3 Words' → 〈Generate〉 |
| music-list-item | Music Data | 커버 아트, 타이틀, 가수, 재생 시간 |

Music Data 플러그인은 레이어 이름을 보고 데이터를 넣는다. 음악 데이터를 정상적으로 불러오려면 프레임 이름이 'Album', 'Art', 'Artist', 'Title', 'Duration'으로 지정되어 있어야 한다. 08~09단계에서 사각형을 'Art'로, 텍스트를 'Title'과 'Artist'로 둔 것이 이 때문이다.

#### 탭 바, 재생 상태 바, 재생 정보 화면

탭 바는 Masters 페이지에서 만든다.

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | search 아이콘을 붙여넣고 `Shift+A` → 정렬 → 높이 → 이름 | 가운데, 80, 'segment' |
| 02 | segment를 3개로 복제하고 아이콘 변경 → 모두 `Shift+A` → 이름 → Horizontal padding | home, person, 'tab-bar', 8 |
| 03 | Fill → Effects의 Background blur | FFFFFF 20%, Blur 40 |
| 04 | 너비 변경 → `Enter`로 세그먼트 전체 선택 → Horizontal resizing | 358, Fill container |
| 05 | tab-bar를 3개로 복제 → 각각 선택되지 않은 세그먼트 두 개의 레이어 불투명도 | 30% |
| 06 | 모두 선택 → Create component set → 프로퍼티 이름과 값 | 'Menu' |

교재는 06단계에서 값을 위에서부터 'account', 'search', 'home'으로 지정하라고 적었는데, 그림에서 위에서부터 켜져 있는 아이콘은 search, home, person 순서라서 값 이름과 켜진 아이콘이 어긋난다. 같은 쪽 10단계 본문이 만들어지는 배리언츠를 'banner'라고 부른 것도 그림과 다음 단계로 보면 'tab-bar'다. 실습 파일에서는 켜진 아이콘에 맞춰 search, home, account 순서로 값을 붙였다.

재생 중인 음악 상태 바 now-playing은 Top 100의 music-list-item과 구조가 같다.

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | `F`로 프레임 → Fill → 이름 → Background blur | 358×64, FFFFFF 20%, 'now-playing', Blur 40 |
| 02 | `R`로 사각형 → Corner radius → 이름 | 48×48, 12, 'Art'. 상하좌우 8 |
| 03 | Title, Artist 텍스트와 play_arrow 아이콘 배치 | Title Bold 16·24, Artist Regular 14·20 60% |
| 04 | music-list-item을 참고해 오토 레이아웃과 리사이징 → 메인 컴포넌트 | 358×Hug |
| 05 | Design 페이지에서 home이 선택된 tab-bar를 Music – 1의 가운데 하단에 놓고 now-playing을 그 위에 놓는다 | 아래에서 16, 간격 16 |

재생 중인 음악 정보 화면은 새 프레임으로 만든다.

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | `F`로 프레임 → 이름 | 390×780, 'Player' |
| 02 | expand_more 아이콘 → `Shift+A` → 패딩 → 이름 → 너비 | 24, 'header', 390 |
| 03 | `R`로 앨범 아트 → Corner radius → 이름 | 342×342, 24, 'Art' |
| 04 | Title, Artist → `Shift+A` → 간격·정렬 → 이름 → 너비 → `Enter`로 둘 다 선택해 Fill container | Title Bold 24·32, Artist Regular 20·24 60%, 간격 4, 가운데, 'music-info', 342 |
| 05 | `F`로 프레임 → 이름 → Fill → Corner radius / 안에 흰색 사각형 | 342×4, 'track', FFFFFF 20%, 2 / 'bar-indicator' |
| 06 | 현재 재생 시간과 전체 재생 시간 텍스트 → `Shift+A` → 간격 | '01:30', '03:20', Regular 12·14, 'time', Auto |
| 07 | time과 track → `Shift+A` | 간격 8, 'play-info' |
| 08 | repeat, fast_rewind, play_arrow, fast_forward, favorite 아이콘 → 크기 조절 → `Shift+A` → 너비·간격 | play_arrow 48×48, fast_rewind·fast_forward 40×40, 'control', 342, Auto |
| 09 | Art, music-info, play-info, control → `Shift+A` → 이름 | 간격 32, H 24, V 8, 'contents' |

08단계에서 아이콘 크기를 바꿔도 모양이 유지되는 것은 아이콘의 Vector가 Scale로 지정되어 있어서 비율을 유지한 채 함께 커지기 때문이다.

![Masters의 컴포넌트와 Player 화면]({{ '/assets/images/club-ecc-ux-ui/figma-p8-music-masters-player.png' | relative_url }})

왼쪽 검은 영역이 Masters다. 실습 파일에서는 페이지를 따로 만들지 않고 캔버스 색 111111을 채운 프레임으로 대신했다. 위쪽에 Icon 섹션의 흰 아이콘 열한 개와 music-list-item, now-playing, album-card가 있고, 아래 오른쪽이 tab-bar 배리언츠 세 개다. 켜진 아이콘만 100%이고 나머지 둘은 30%다. 색을 바꾸지 않고 흰색 하나의 불투명도로 선택 상태를 구분한다. 아래 왼쪽은 교재 본문의 순서대로 값을 붙였을 때 이름과 아이콘이 어긋나는 것을 보려고 남겨 둔 비교용이다. 오른쪽은 Player 화면이다. 제목과 가수, 재생 시간과 트랙, 다섯 개의 컨트롤이 모두 폭 342에 맞춰져 있고, 양 끝에 붙어야 하는 time과 control은 간격 Auto로 벌렸다. 반투명한 바는 FFFFFF 20%와 Background blur 40의 조합으로, 5주차 PART 3의 글래스모피즘 카드와 같은 원리다.

#### 검색 화면

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | `F`로 새 프레임 → 이름 | 390×844, 'Music – 2' |
| 02 | Music – 1 선택 → `Ctrl+Alt+C` → Music – 2 선택 → 붙여넣기 | 그레이디언트 배경 복사 |
| 03 | search 아이콘과 문구 → `Shift+A` → 간격·패딩 → 이름 | '어떤 음악을 찾으세요?' Medium 16·24, 간격 8, H 16, V 12, 'search-bar' |
| 04 | Fill → Background blur → 아이콘과 문구의 레이어 불투명도 | FFFFFF 20%, Blur 40, 50% |
| 05 | `T`로 '인기 검색어' / 'Chip' 텍스트 → `Shift+A` → Stroke '+' → 이름 | Bold 20·24 / Bold 14·24, H 12, V 8, 'chip' |
| 06 | chip을 여러 개 복제 → 오토 레이아웃 → 방향 → 간격 → 이름 | Wrap, 8, 'search-words' |
| 07 | search-words 선택 → `Enter` → Lorem ipsum의 '2 Words' → 〈Generate〉 | 칩이 2줄까지만 넘치게 길이 조절 |
| 08 | 제목과 search-words → 오토 레이아웃 | 간격 16, H 24, V 16, 'popular-section' |
| 09 | Masters에서 `R`로 사각형, Title·Artist 텍스트 → Title 레이어 이름 변경 | 160×160 'Art', 'Album' |
| 10 | 텍스트 둘을 'music-info'로, Art와 함께 'album-card'로 묶어 컴포넌트 → 리사이징 → Truncate text | Fill container, Max lines 2 |
| 11 | album-card 2개 → 오토 레이아웃 / 아래로 복제해 전체 오토 레이아웃 | 간격 22 'album-row' / 간격 16 'album-list' |
| 12 | '추천 앨범' 제목과 album-list → 오토 레이아웃 | 간격 16, H 24, V 16, 'album-section' |
| 13 | Music Data로 앨범 정보를 채우고, tab-bar를 복사해 프로퍼티 변경 | Menu = search |

02단계는 PART 7의 첫 번째 팁인 속성 복사다. 화면 배경의 그레이디언트를 다시 만들지 않고 프레임에서 프레임으로 옮긴다. 04단계의 50%는 플레이스홀더, 곧 입력 전의 안내 문구라는 표시다. 06단계의 Wrap은 가로로 놓다가 너비를 넘으면 다음 줄로 넘기는 방향으로, 길이가 제각각인 칩 목록에 쓴다. 09단계에서 텍스트 레이어 이름을 'Album'으로 바꾼 것은 Music Data가 앨범 제목을 넣을 자리를 이름으로 찾기 때문이다. 텍스트 레이어의 이름은 기본으로 텍스트 내용을 따라가지만 플러그인이나 프로토타입에서 쓰려고 바꿀 수 있고, 이름을 모두 지워 공백으로 두면 다시 텍스트 내용과 같게 초기화된다고 한다.

![검색 화면 Music – 2]({{ '/assets/images/club-ecc-ux-ui/figma-p8-music-search.png' | relative_url }})

위에서부터 search-bar, popular-section, album-section이다. 검색창의 아이콘과 문구는 50%로 흐리게 보이고, 칩 다섯 개는 한 줄에 세 개가 들어간 뒤 나머지 둘이 다음 줄로 넘어갔다. 앨범 카드는 160 두 개와 간격 22를 더해 342가 되어 좌우 패딩 24를 뺀 콘텐츠 폭에 딱 맞는다. 두 번째 카드의 제목은 두 줄로 내려갔는데, Max lines 2라서 이보다 길어지면 말줄임표가 붙는다. 탭 바는 같은 컴포넌트에서 Menu 값만 search로 바꾼 것이라 돋보기만 밝게 켜져 있다.

#### 스크롤, 포지션, 인터랙션

화면을 다 만든 뒤 스크롤과 화면 이동을 설정한다.

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | Music – 1의 img-wrap 안 img를 복제해 내용을 늘리고, img-wrap 너비를 줄인다 | 342 |
| 02 | img-wrap → Prototype의 Scroll behavior | Overflow Horizontal |
| 03 | now-playing과 tab-bar 선택 → Scroll behavior | Position Fixed (stay in place) |

Position에는 세 가지가 있다.

| Position | 동작 |
| --- | --- |
| Scroll with parent | 부모 프레임과 함께 스크롤된다 |
| Fixed (stay in place) | 제자리에 고정된다 |
| Sticky (stop at top edge) | 스크롤되다가 위쪽 끝에 닿으면 멈춘다 |

프레임 안에 Position이 Fixed인 오브젝트가 있으면 Layer 패널이 FIXED 영역과 SCROLLS 영역으로 나뉜다. Music – 1에서는 now-playing과 tab-bar가 FIXED에, 나머지 섹션이 SCROLLS에 들어간다.

다음은 음악 목록을 누르면 Player가 아래에서 올라오는 인터랙션이다.

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | Player 프레임을 `Ctrl+X`로 잘라 Music – 1 안에 `Ctrl+V` → Position | Fixed |
| 02 | Layer 패널 FIXED 영역에서 Player를 가장 아래쪽으로 옮긴다 | now-playing, tab-bar, Player 순 |
| 03 | Music – 1을 `Alt`+드래그로 복제 | Music – 1이 두 개 |
| 04 | 첫 번째 Music – 1의 Player를 화면 아래쪽으로 완전히 숨긴다 | `Spacebar`를 누른 채 드래그 |
| 05 | `Shift+E` → 첫 번째 Music – 1의 music-list-item을 두 번째 Music – 1에 연결 | On click, Navigate to, Smart animate, Slow – 400ms |
| 06 | 두 번째 Music – 1의 Player 안 expand_more를 Back 인터랙션에 연결 | On click, Back |

마지막은 탭 바로 홈과 검색 화면을 오가는 전환이다.

| 단계 | 할 일 | 수치·설정 |
| --- | --- | --- |
| 01 | Music – 1의 now-playing을 복사해 Music – 2에 붙여넣고, Music – 2의 tab-bar도 Position 설정 | Fixed |
| 02 | 두 Music – 1에서 `Shift`+클릭으로 검색 세그먼트를 모두 선택 → Music – 2로 연결 | On click, Push 오른쪽, Slow – 300ms, Animate matching layers 체크 |
| 03 | Music – 2의 home 세그먼트 → 첫 번째 Music – 1로 연결 | 같은 설정, Push 왼쪽 |
| 04 | Music – 1 선택 → `Shift+Spacebar` | [Preview]에서 확인 |

네 가지 인터랙션을 한 표로 모으면 다음과 같다.

| 인터랙션 | 출발 | 도착 | 액션 | 애니메이션 |
| --- | --- | --- | --- | --- |
| 재생 화면 등장 | 첫 번째 Music – 1의 music-list-item | 두 번째 Music – 1 | Navigate to | Smart animate, Slow 400ms |
| 재생 화면 닫기 | 두 번째 Music – 1의 expand_more | 이전 화면 | Back | |
| 검색으로 이동 | 두 Music – 1의 search 세그먼트 | Music – 2 | Navigate to | Push 오른쪽, Animate matching layers, Slow 300ms |
| 홈으로 이동 | Music – 2의 home 세그먼트 | 첫 번째 Music – 1 | Navigate to | Push 왼쪽, Animate matching layers, Slow 300ms |

![홈 화면과 Player가 올라온 상태]({{ '/assets/images/club-ecc-ux-ui/figma-p8-music-home.png' | relative_url }})

두 화면 모두 이름은 Music – 1이다. 왼쪽은 Player가 화면 아래로 숨어 있는 상태이고 오른쪽은 올라온 상태다. 두 프레임에서 Player는 이름이 같고 위치만 다르므로, 쇼핑몰 배너의 img-slide와 마찬가지로 Smart animate가 그 차이를 아래에서 위로 미끄러져 올라오는 움직임으로 채운다. 오른쪽 화면에서 Player가 올라와도 now-playing과 tab-bar가 그 위에 보이는 것은 02단계에서 Player를 FIXED 영역의 가장 아래쪽, 곧 고정 레이어 가운데 가장 뒤에 두었기 때문이다. 왼쪽 화면의 추천 플레이 리스트는 두 번째 카드가 잘려 있어 가로 스크롤 영역임을 알 수 있고, Top 100 목록은 재생 바와 탭 바 뒤로 비쳐 보인다. 탭 바 전환에서 체크한 Animate matching layers는 두 화면에 같은 이름으로 있는 레이어를 밀어내지 않고 자리에 두는 옵션이다. 그래서 Push로 화면이 옆으로 밀릴 때도 tab-bar와 now-playing은 움직이지 않고 콘텐츠만 바뀐다.

## 용어 정리

| 용어 | 원어 | 뜻 |
| --- | --- | --- |
| 섹션 | Section | 캔버스 영역을 구분하는 최상위 그룹 요소. `Shift+S`. 묶어도 프레임 라벨과 프로토타입 인터랙션이 유지된다 |
| 개발 준비 완료 | Ready for dev | 섹션의 'Mark as ready for dev'로 붙이는 초록색 라벨. Open in Dev Mode, Remove ready status를 고른다 |
| 스타일 | Style | 반복해서 쓰는 속성을 저장해 재사용하는 기능. Color, Text, Effect, Grid 네 종류 |
| Local styles | | 현재 파일의 스타일 목록. 캔버스 여백을 클릭하면 Design 탭에 보인다 |
| 팀 라이브러리 | Team Library | 파일 사이에서 컴포넌트, 스타일, 변수를 공유하는 기능. Professional Plan 이상 |
| 디자인 라이브러리 / 디자인 파일 | | 교재 용어. 라이브러리를 배포한 파일 / 배포된 라이브러리를 사용하는 파일 |
| Publish | | 라이브러리 배포. 수정 뒤에는 Publish N change로 재배포한다 |
| Side by side / Overlay | | 업데이트 리뷰 방식. 나란히 / 겹쳐서 |
| 리소스 도구 | Resources | Components, Plugins를 찾는 도구. `Shift+I` |
| 로렘 입숨 | Lorem ipsum | 의미 없이 나열된 단어·문장으로 된 더미 텍스트. 같은 이름의 플러그인으로 생성한다 |
| 속성 복사 | Copy properties | 오브젝트의 속성만 복사. `Ctrl+Alt+C` |
| Deep select | | `Ctrl`+클릭으로 겹친 레이어의 최하위 요소를 선택 |
| Paste to replace | | 선택한 오브젝트를 복사한 오브젝트로 교체. 왼쪽 상단 위치가 유지된다 |
| 내비게이션 바 / 탑 앱 바 | Navigation bars / Top app bar | 화면 위쪽에서 현재 위치를 보여 주고 계층 탐색을 돕는 컴포넌트. iOS / 안드로이드 이름 |
| 탭 바 | Tab bars | 화면 최하단에서 서비스 전체 탐색을 돕는 컴포넌트. 안드로이드에서는 내비게이션 바 |
| 세그먼트 | segment | 탭 바의 기본 단위 |
| Material Symbols | | 구글이 제공하는 아이콘 플러그인. Weight, Fill, Grade, Optical size 옵션 |
| Bounding box | | Material symbols 아이콘에 마스크로 들어오는 도형. 지우고 벡터 이름을 통일한다 |
| Create multiple components | | 선택한 오브젝트를 각각 컴포넌트로 만든다 |
| Create component set | | 선택한 컴포넌트를 배리언츠로 묶는다 |
| Strokes per side | | 프레임의 특정 변에만 외곽선을 긋는다 |
| Overflow | | Scroll behavior의 스크롤 방향. No scrolling, Horizontal, Vertical, Both directions |
| 인디케이터 | indicator | 배너의 순서를 표시하는 점 묶음 |
| After delay | | 지정한 시간이 지나면 자동으로 실행되는 트리거 |
| Change to | | 배리언츠의 다른 값으로 바꾸는 액션 |
| Smart animate | | 이름이 같은 레이어의 차이를 움직임으로 이어 주는 애니메이션 |
| Instant | | 애니메이션 없이 즉시 전환 |
| Instance swap 프로퍼티 | | 인스턴스 안의 중첩 컴포넌트를 다른 컴포넌트로 바꾸는 프로퍼티. Preferred values로 목록을 정한다 |
| Position | Scroll with parent / Fixed / Sticky | 스크롤할 때의 위치. 부모와 함께 / 제자리 고정 / 위쪽 끝에서 멈춤 |
| FIXED / SCROLLS 영역 | | Fixed 레이어가 있을 때 Layer 패널이 나뉘는 두 구역 |
| Selection colors | | 선택 영역에 쓰인 색을 모아 한 번에 바꾸는 패널 |
| Masters 페이지 | | 메인 컴포넌트만 모아 두는 별도 페이지 |
| 간격 Auto | | 요소를 양 끝에 두고 남은 공간을 나누는 오토 레이아웃 간격 |
| Background blur | | 레이어 뒤를 흐리게 하는 이펙트. 예제는 FFFFFF 20%에 Blur 40 |
| Music Data | | 커버 아트, 타이틀, 가수, 재생 시간을 넣는 플러그인. 레이어 이름 Album, Art, Artist, Title, Duration을 읽는다 |
| 플레이스홀더 | Placeholder | 입력 전에 흐리게 보이는 안내 문구 |
| 칩 | Chip | 검색어 하나를 담는 테두리 태그 |
| 핫스팟 | Hotspot | 프로토타입 연결을 시작하는 클릭 영역 |
| Back | | 이전 화면으로 돌아가는 액션 |
| Push | | 새 화면이 기존 화면을 밀어내는 전환 |
| Animate matching layers | | 전환 중에 두 화면의 같은 이름 레이어를 자리에 두고 이어 주는 옵션 |

## 정리

PART 7에서 기억할 것.

- 섹션은 최상위 그룹 요소이고 `Shift+S`로 만든다. 프레임을 묶어도 프레임 라벨과 프로토타입 인터랙션이 유지된다
- 섹션에 Ready for dev를 표시하면 개발자가 확인할 화면이 구분된다. 섹션 안의 메인 컴포넌트는 인스턴스 스왑 목록에서 섹션 이름으로 묶인다
- 섹션만 지우고 내용을 남기려면 `Ctrl+Backspace`를 쓴다
- 스타일은 Color, Text, Effect, Grid 네 종류이고 만드는 절차는 패널의 'Style' 아이콘 → '+' → Name → Create style로 같다
- 스타일 속성을 바꾸면 그 스타일이 적용된 모든 오브젝트가 동시에 바뀐다. 여러 스타일은 `Shift`로 선택해 Add new folder로 묶는다
- 팀 라이브러리는 Professional Plan 이상에서 컴포넌트, 스타일, 변수를 파일 사이에 공유한다. 배포는 Publish, 적용은 토글, 업데이트는 재배포 뒤 Review와 Update all이다
- 플러그인은 리소스 도구(`Shift+I`), 오른쪽 클릭의 Saved plugins, 빠른 실행(`Ctrl+/`)으로 실행한다. Lorem ipsum, SkewDat, Arc, Faker처럼 대상을 선택해야 실행되는 것이 있다
- 속성 복사는 `Ctrl+Alt+C` 뒤 `Ctrl+V`이고 Stroke는 색상만 복사된다. Paste to replace는 왼쪽 상단 위치를, `Ctrl+Shift+V`는 텍스트 스타일을 유지한다
- `Ctrl`+클릭은 최하위 요소를 선택하고, `Enter`는 자식 전체를, `Shift+Enter`는 부모를 선택한다. `Alt`는 간격을 보여 준다

PART 8의 쇼핑몰 메인 화면에서 기억할 것.

- Material symbols 아이콘은 Bounding box를 지우고 벡터 레이어 이름을 'Vector'로 통일한다. 그래야 스왑해도 색이 유지된다
- 밑줄과 구분선은 Stroke에 Strokes per side를 걸어 만든다. 밑줄 폭과 메뉴 간격을 따로 다루려고 오토 레이아웃을 두 겹으로 나눈다
- 가로 스크롤은 프레임 너비를 줄이고, Clip content를 켜고, Overflow를 Horizontal로 두는 순서다
- 무한 순환 배너는 첫 장과 같은 네 번째 슬라이드를 더 두고 After delay 3000ms와 Smart animate로 넘기다가 마지막에서 처음으로는 1ms, Instant로 바꾼다. img-slide의 이름은 모두 같아야 한다
- 말줄임은 Fill container와 Truncate text, Max lines의 조합이다. 세로형 카드는 2줄, 가로형 카드는 1줄이다
- segment 하나에 Instance swap(Icon)과 Text(Label) 프로퍼티를 붙여 탭 다섯 개를 만든다. `Enter`로 세그먼트를 모두 골라 Fill container로 두면 균등하게 나뉜다
- 상단 바, 탭 메뉴, 탭 바는 Position을 Fixed로 둔다

PART 8의 음악 앱 화면에서 기억할 것.

- 메인 컴포넌트는 별도의 Masters 페이지에 두고 디자인에는 인스턴스만 쓴다. 의도치 않은 수정을 막고 메인을 찾기 쉽게 하기 위해서다
- 흰 텍스트의 위계는 레이어 불투명도로 만든다. Artist는 60%, 플레이스홀더는 50%, 선택되지 않은 탭은 30%다
- 반투명한 바는 FFFFFF 20%에 Background blur 40이다. 양 끝에 붙일 요소는 간격 Auto로 벌리고, 칩 목록은 Wrap으로 줄바꿈한다
- Music Data는 레이어 이름 Album, Art, Artist, Title, Duration을 읽으므로 이름을 맞춰 둔다
- Fixed인 레이어가 있으면 Layer 패널이 FIXED와 SCROLLS로 나뉜다. Player를 FIXED 영역 가장 아래에 두어야 재생 바와 탭 바가 Player 위에 보인다
- 화면 등장은 같은 프레임을 복제해 Player 위치만 다르게 두고 Smart animate로 잇는다. 닫기는 Back이다
- 화면 전환은 Push에 Animate matching layers를 체크한다. 두 화면에 같은 이름으로 있는 tab-bar와 now-playing이 자리를 지킨다
