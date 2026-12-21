---
title: SOLIDWORKS 판금 전개도 DXF로 내보내기 (굽힘선 레이어·방향 맞추기·점검)
description: SOLIDWORKS 판금 부품을 도면 없이 레이저 가공용 DXF로 바로 내보내는 방법. 내보낼 항목 고르기, 굽힘선 위·아래 레이어 나누기, 원점·방향 맞추기, 전개 크기 검산과 파이썬 점검까지 예제로 정리했습니다.
date: 2026-12-21
category: cad
tags: SOLIDWORKS, 판금, 전개도, DXF, 레이저가공
slug: solidworks-sheetmetal-flat-pattern-dxf
---

SOLIDWORKS로 판금 부품을 그렸다면 레이저 업체에 보낼 전개도 DXF는 도면을 따로 만들지 않고 부품에서 바로 뽑을 수 있습니다. 이 글에서는 **판금 부품 → 전개 DXF**를 내보내는 두 가지 방법, 굽힘선을 위·아래 방향별 레이어로 나누는 설정, 원점과 X·Y 방향 맞추기, 그리고 내보낸 파일이 맞는지 크기를 검산하고 파이썬으로 확인하는 순서까지 정리합니다.

화면 이름은 **SOLIDWORKS 2022 영문 도움말 기준**으로 적었습니다. 한글판 메뉴 이름은 버전마다 조금씩 다를 수 있어서 영문 이름을 그대로 둡니다.

## 도면을 거치지 않는 이유

예전에는 전개 뷰를 넣은 도면을 만들고 그 도면을 DXF로 저장하는 경우가 많았습니다. 그런데 이 길로 가면 문제가 몇 가지 따라옵니다. 제가 실무에서 겪은 것만 꼽아도 셋입니다.

- 도곽, 치수, 주석이 같이 딸려 나와 업체가 지워야 합니다.
- 뷰 축척이 1:1이 아니면 DXF 크기가 틀어집니다.
- 부품을 고친 뒤 도면을 갱신하지 않으면 옛 전개도가 그대로 나갑니다.

부품에서 바로 내보내면 모델을 펴지 않아도 되고 도면도 필요 없습니다. 지금 모델 상태 그대로 전개 형상이 나가니 위 세 가지 걱정이 줄어듭니다.

## 내보내는 두 가지 방법

| 방법 | 여는 곳 | 그다음 |
|---|---|---|
| 트리에서 바로 | FeatureManager 트리의 Flat-Pattern 오른쪽 클릭 → Export to DXF / DWG | 저장할 이름을 정하면 DXF/DWG Output PropertyManager가 뜸 |
| 다른 이름으로 저장 | File > Save As → 파일 형식에서 .dxf 또는 .dwg 선택 | 저장하면 DXF/DWG Output PropertyManager가 뜸 |

어느 쪽이든 같은 DXF/DWG Output 창으로 이어집니다. 여기서 Export 종류를 **Sheet metal**로 고르면 전개 형상을 절단용으로 내보냅니다.

## 내보낼 항목 고르기 (Entities to Export)

Sheet metal을 고르면 아래 항목을 켜고 끌 수 있습니다.

| 항목 | 뜻 | 참고 |
|---|---|---|
| Geometry | 전개 외곽과 구멍 같은 형상 | 기본으로 켜져 있음 |
| Hidden edges | 숨은선 | Geometry를 켤 때만 고를 수 있음 |
| Library features | 라이브러리 피처 | Geometry를 켤 때만 고를 수 있음 |
| Forming tools | 성형 공구 | |
| Bend lines | 굽힘선 | 끄면 굽힘선 없는 DXF |
| Sketches | 스케치 | |
| Bounding box | 전개 형상을 감싸는 사각형 | |

레이저용이라면 저는 이렇게 씁니다. 정답이라기보다 제 방식입니다.

1. **Geometry만 켭니다.** 자를 선은 이것으로 충분합니다.
2. **Sketches는 끕니다.** 모델에 남아 있던 기준 스케치가 자르는 선처럼 보여서 업체가 헷갈립니다.
3. 굽힘선은 업체가 원할 때만 켜고 그때는 레이어를 나눠서 보냅니다(다음 절).

## 굽힘선 레이어 나누기

굽힘선을 보낼 때는 위로 굽히는 선과 아래로 굽히는 선을 다른 레이어에 두면 절곡 작업자가 방향을 헷갈리지 않습니다. 설정 순서는 이렇습니다.

1. File > Save As → 파일 형식 .dxf → **Options**
2. **Custom Map SOLIDWORKS to DXF/DWG**에서 Enable을 켭니다.
3. DXF/DWG Output 창에서 **Bend lines**를 켭니다.
4. **SOLIDWORKS to DXF/DWG Mapping** 창이 뜨면 항목마다 내보낼 레이어를 정합니다.

이 매핑 창에서 위 방향 굽힘과 아래 방향 굽힘을 서로 다른 레이어로 보낼 수 있습니다. Bounding box도 레이어를 따로 정할 수 있습니다.

레이어 이름은 업체와 맞추면 됩니다. 예를 들면 다음처럼 쓸 수 있는데 이것은 예시일 뿐입니다.

| 레이어 | 넣는 것 |
|---|---|
| 0 | 전개 외곽·구멍 |
| BEND_UP | 위로 굽히는 굽힘선 |
| BEND_DOWN | 아래로 굽히는 굽힘선 |

## 원점과 방향 맞추기 (Output Alignment)

DXF를 열었을 때 부품이 비스듬히 누워 있거나 원점이 엉뚱한 곳에 있으면 업체에서 다시 돌려야 합니다. Output Alignment에서 미리 맞춰 둡니다.

| 칸 | 하는 일 |
|---|---|
| Origin | 원점으로 쓸 꼭짓점을 클릭. 비워 두면 모델 원점 |
| X axis | X 방향으로 쓸 모서리 선택 |
| Y axis | Y 방향으로 쓸 모서리 선택 (X와 직각인 모서리) |
| Reverse X Axis Direction / Reverse Y Axis Direction | 방향 뒤집기 |

긴 변을 X로, 왼쪽 아래 꼭짓점을 원점으로 잡아 두면 DXF를 열자마자 크기를 재기 쉽습니다.

Export Options에서는 **Single file**(한 파일)과 **Separate files**(따로 파일) 중에 고릅니다.

## 미리보기 창에서 마지막 정리

저장을 누르면 **DXF/DWG Cleanup** 창에 미리보기가 나옵니다. 여기서 필요 없는 선을 골라 **Remove Entities**로 지울 수 있고 Undo, Redo, Zoom to Fit 같은 도구도 있습니다. 이 창에서 지운 것은 DXF에만 반영되고 모델은 바뀌지 않습니다.

## 예제: ㄷ자 부품으로 크기 검산

내보낸 DXF가 맞는지는 손 계산과 비교해 보면 바로 압니다. 아래 가상 부품으로 해 보겠습니다. 공식은 [판금 전개 길이 엑셀 글](/posts/sheetmetal-flat-length-excel/)과 같습니다.

- 두께 T = 2, 안쪽 R = 2, K = 0.4
- 바깥 치수 30 × 50 × 30 (ㄷ자, 90° 굽힘 2회), 폭 100
- 가운데에 Ø10 구멍 하나

1. BA = 3.1416/180 × 90 × (2 + 0.4×2) = 4.398
2. OSSB = tan45° × (2+2) = 4.000
3. BD = 2×4 − 4.398 = 3.602
4. 전개 = 110 − 3.602×2 = **102.80 mm**

그러니 DXF 외곽은 **102.80 × 100**이어야 합니다.

굽힘선 위치도 확인할 수 있습니다. 첫 번째 굽힘선은 30 − 4 = 26 에 BA/2 = 2.199 를 더한 28.20 자리, 두 번째는 102.80 − 28.20 = 74.60 자리에 있어야 합니다.

SOLIDWORKS 판금에 넣은 K-factor나 굽힘 표가 업체 값과 다르면 이 숫자가 어긋납니다. 내보낸 뒤에 한 번은 꼭 재 보세요.

## 파이썬으로 DXF 확인하기

DXF를 CAD로 열어 재도 됩니다. 다만 파일이 많으면 파이썬 쪽이 편합니다. 아래 코드는 단위, 레이어별 선 종류와 개수, 0번 레이어 외곽 크기를 한 번에 보여 줍니다.

먼저 ezdxf를 설치합니다.

```
pip install ezdxf
```

`dxf_check.py`로 저장합니다.

```python
import sys
from collections import Counter
import ezdxf
from ezdxf import bbox

doc = ezdxf.readfile(sys.argv[1])
msp = doc.modelspace()
print("단위($INSUNITS):", doc.header.get("$INSUNITS", 0), "(4 = mm)")

# 레이어별·종류별 개수
cnt = Counter((e.dxf.layer, e.dxftype()) for e in msp)
for (layer, kind), n in sorted(cnt.items()):
    print(f"{layer:10} {kind:12} {n}")

# 외곽 크기는 0번 레이어(형상)만으로 잰다
geo = [e for e in msp if e.dxf.layer == "0"]
box = bbox.extents(geo)
print(f"외곽 크기: {box.size.x:.2f} x {box.size.y:.2f}")
```

실행합니다.

```
python dxf_check.py Flat_ㄷ자.dxf
```

위 ㄷ자 예제(굽힘선을 BEND_UP 레이어에 넣은 가상 부품)로 돌린 결과입니다.

```
단위($INSUNITS): 4 (4 = mm)
0          CIRCLE       1
0          LWPOLYLINE   1
BEND_UP    LINE         2
외곽 크기: 102.80 x 100.00
```

외곽 102.80 × 100.00이 손 계산과 같고 구멍 1개, 굽힘선 2개가 BEND_UP 레이어에 들어 있습니다. 단위도 4(mm)입니다. 열린 선이나 겹친 선까지 보고 싶다면 [레이저 DXF 정리 점검표](/posts/laser-dxf-cleanup-checklist/)의 코드를 같이 쓰면 됩니다.

## 자주 하는 실수

| 실수 | 결과 | 막는 법 |
|---|---|---|
| Sketches를 켠 채 내보냄 | 기준 스케치가 자르는 선처럼 들어감 | Geometry만 켜기 |
| 도면 뷰에서 DXF 저장 | 도곽·치수가 딸려 나오고 축척이 틀어질 수 있음 | Flat-Pattern에서 바로 내보내기 |
| 굽힘선을 외곽과 같은 레이어에 둠 | 굽힘선까지 잘릴 수 있음 | 굽힘선은 따로 레이어 |
| Output Alignment를 비워 둠 | 부품이 비스듬하거나 원점이 멂 | 원점·X·Y 모서리 지정 |
| 업체 K-factor 확인 안 함 | 전개 크기가 업체 계산과 다름 | 내보낸 뒤 외곽 크기 재기 |

## 정리

- 판금 전개 DXF는 Flat-Pattern 오른쪽 클릭 → Export to DXF / DWG로 도면 없이 바로 뽑습니다.
- 레이저용은 Geometry만 켜고 굽힘선은 필요할 때 Custom Map으로 위·아래 레이어를 나눕니다.
- 내보낸 뒤에는 외곽 크기를 손 계산(예제 102.80 × 100)과 맞춰 보고 파이썬으로 레이어와 개수를 확인합니다.

다음 글에서는 AutoCAD 외부 참조(XREF) 경로가 깨졌을 때 고치는 법을 정리하겠습니다.
