---
title: AI-CAD 개발일지 11/28 — 자동 조립 명령과 SOLIDWORKS API 정리
description: AI-CAD 개발일지. 3D 보기에 결과 목록을 붙이고, STEP 여러 개를 자동으로 조립하는 autojoin 명령을 만들고, SOLIDWORKS API 문서를 정리했다.
date: 2026-11-28
category: aicad
tags: AI-CAD, 개발일지, 판금 전개, Claude Code, 파이썬
slug: ai-cad-devlog-2026-11-28
---

3D 보기 창을 좀 더 쓸 만하게 했다. 결과 폴더를 열면 장 목록이 나오고 ↑↓ 키로 넘긴다. 홈과 작업 칸에 [3D 보기] 버튼을 달았고, 2D→3D가 끝나면 3D 보기가 알아서 열린다. 마우스 휠 방향은 AutoCAD처럼 앞으로 굴리면 확대되게 했다. 휠 방향이 평소 쓰는 CAD랑 반대면 계속 헷갈린다.

어제 시작한 자동 조립은 명령(aicad autojoin)으로 만들었다. STEP 파일 여러 개를 넣으면 조립하고 결과와 등각 그림을 남긴다. 2D→3D 결과 폴더를 통째로 넣어도 된다. 바닥이 될 부품은 위에서 봤을 때 면적이 가장 큰 걸로 고른다. 구멍이 없는 판끼리 끝을 맞대는 경우도 처리했고, SOLIDWORKS 부품은 STEP으로 저장한 다음 같은 방식으로 조립한다.

오후에는 SOLIDWORKS API 문서를 읽고 정리했다. 판금, 조립 메이트, BOM·풍선, 분해 애니메이션 쪽이다. 우리가 쓰는 BD 계산이 SOLIDWORKS의 Bend Deduction 방식과 같다는 걸 원문으로 확인했다. 정리한 함수 이름 537개를 실제 API와 대조했더니 없는 이름이 2개 있었다. 문서만 믿고 코드를 짰으면 거기서 막혔을 거다. 정리한 김에 분해 애니메이션을 AVI로 저장하는 기능도 넣었는데, 기본은 꺼 뒀다.

## 한 것

- 3D 보기: 결과 폴더 장 목록·↑↓, [3D 보기] 버튼, 2D→3D 뒤 자동으로 열기, 휠 앞 = 확대
- 자동 조립 aicad autojoin (STEP 여러 개 또는 결과 폴더, 바닥 = 위에서 본 면적 최대)
- 구멍 없는 판끼리 끝 맞춤, SOLIDWORKS 부품 → STEP → 자동 조립
- SOLIDWORKS API 정리 (BD = Bend Deduction 확인, 이름 537개 중 없는 이름 2개)
- 분해 애니메이션 AVI 저장 (기본 끔)

---

AI-CAD는 판금 전개, 도면 정리, SOLIDWORKS 3D↔2D 일을 한 창에서 하려고 만들고 있는 개인용 프로그램입니다(Python·PySide6, Claude Code와 같이 작업). 다른 날 일지는 [AI-CAD 개발](/category/aicad/)에 모아 두었습니다.
