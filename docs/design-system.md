# 주문분류 & 내역 디자인 시스템

칠보당 계산대에서 쓰는 정산 도구. 성격은 **정확함, 차분함, 약간 따뜻함**.
화면 대부분은 조용한 회색이고, 색은 최종 금액 같은 꼭 봐야 할 곳에만 쓴다.

토큰은 [src/index.css](../src/index.css)에 있다. 테마(classic / modern)와 다크 모드가 같은 이름의 값을 바꾸므로, 화면 코드는 토큰 이름만 쓴다.

## 색

### 브랜드 (테마마다 다름)

| 토큰 | classic | modern | 쓰는 곳 |
|---|---|---|---|
| `brand-primary` | #0A3D62 남색 | #0F172A | 로고 타일, 주요 버튼, 굵은 금액 |
| `brand-accent` | #D4AF37 금색 | #3B82F6 | 선택된 탭·버튼의 **바탕**, 밑줄, 점 |
| `brand-accent-ink` | #7A5C0E | #1D4ED8 | 강조색을 **글자**로 쓸 때 (흰 바탕 대비 6:1 이상) |
| `brand-bg` | #F9F9F9 | #EEF2F7 | 페이지 바탕 |
| `brand-input` | #F0E7D6 | #FFFFFF | 주문내용 입력란 |

> `text-brand-accent`는 흰 바탕에서 2.1:1이라 읽히지 않는다. 밝은 바탕의 글자는 `text-brand-accent-ink`, 항상 어두운 문자발송 카드 안에서는 `text-brand-accent` 그대로 쓴다.

### 의미 토큰 (밝음 / 다크)

| 토큰 | 밝음 | 다크 | 쓰는 곳 |
|---|---|---|---|
| `ink` | #18181B | #F4F4F5 | 본문, 금액 |
| `ink-2` | #52525B | #D4D4D8 | 보조 설명 |
| `ink-muted` | #71717A | #A1A1AA | 라벨, 시세 표시, 빈 상태 (4.5:1 이상) |
| `surface` | #FFFFFF | #18181B | 패널 |
| `surface-sunken` | #FAFAFA | #27272A | 요약 카드, 입력 묶음 |
| `line` | 검정 10% | 흰색 10% | 테두리 |

상태색은 의미가 있을 때만: 추가·성공 `emerald-600/700`, 오류·차감 경고 `rose-600`.

## 글자

글꼴은 classic은 시스템 산세리프, modern은 Pretendard. 한글은 `word-break: keep-all`, 숫자는 전체 `tabular-nums`.

| 단계 | 크기 | 쓰는 곳 |
|---|---|---|
| `text-xs` | 12px | 라벨, 탭, 보조 정보 (최소 크기, 그 아래 금지) |
| `text-sm` | 14px | 목록, 버튼 |
| `text-base` | 16px | 카드 제목, 모던 테마 입력란 |
| `text-2xl` | 24px | 최종 금액 |

굵기는 400 / 500 / 700. 대문자 변환, 넓은 자간, 기울임은 쓰지 않는다.

## 모서리와 간격

| 토큰 | 값 | 쓰는 곳 |
|---|---|---|
| `rounded-lg` | 8px | 탭 버튼, 작은 칩, 입력 안쪽 |
| `rounded-xl` | 12px | 버튼, 입력, 탭 묶음 |
| `rounded-2xl` | 16px | 카드, 요약 카드, 문자발송 카드 |
| `rounded-3xl` | 24px | 바깥 패널, 팝업 |

안쪽 모서리 = 바깥 모서리 − 사이 여백 (탭 묶음 12px, 여백 4px → 탭 8px).
간격은 4px 단위: 카드 안 `p-5`, 패널 안 `p-6`, 묶음 사이 `space-y-6`.

## 컴포넌트

- **탭:** `rounded-xl` 묶음 안에 `rounded-lg` 버튼. 줄어들지 않고(`shrink-0 whitespace-nowrap`) 자리가 모자라면 다음 줄로 넘어간다(`flex-wrap`). 선택: 계산 탭은 `bg-brand-accent`, 분류·링크 탭은 `bg-brand-primary`.
- **버튼:** 주요 `bg-brand-accent` 또는 `bg-brand-primary` + 흰 글자, 보조 `bg-zinc-100`. 누를 때만 `active:scale-[0.98]`, 전환은 `transition-colors`.
- **입력:** `rounded-xl`, 테두리 `line`, 포커스 시 강조색 링. 라벨은 위에 `text-xs text-ink-muted`.
- **최종 합산 결과 카드:** `surface-sunken` 바탕 + `line` 테두리. 화면에서 유일하게 강조하는 곳은 최종 금액 숫자(`text-2xl`)와 그 아래 금색 밑줄.
- **문자발송 카드:** 테마와 관계없이 `bg-zinc-900` 고정 (문자 미리보기). 안에서는 `text-brand-accent`를 그대로 쓴다.
- **팝업:** `createPortal`로 body에 띄우고 `rounded-3xl`, `shadow-2xl`은 팝업에만.

## 하지 않는 것

- 바탕에 강조색 채우기 (예전 노란 요약 카드)
- 색 그림자, 큰 그림자 (팝업 제외), `transition-all`, 마우스를 올렸을 때 커지는 효과
- 이모지 아이콘 (아이콘은 lucide, 16px 안팎)
