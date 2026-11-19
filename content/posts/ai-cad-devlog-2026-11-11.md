---
title: AI-CAD 개발일지 11월 11일: 커밋 3개, 빼빼로 데이
description: 판금 설계 보조 프로그램 AI-CAD를 Claude Code로 만든 개발일지. 회사 PC 이식용 requirements.txt·setup.bat.
date: 2026-11-11
category: aicad
tags: AI-CAD, 개발일지, 판금 전개, Claude Code, 파이썬
slug: ai-cad-devlog-2026-11-11
---

> 11월 11일 수요일 · 날씨: 빼빼로 데이, 우리는 setup.bat · 오늘의 커밋 3개

세상은 빼빼로를 주고받는데 우리는 setup.bat을 만들었다. 길쭉하다는 점에서 통하는 데가 있다.

오늘의 주제는 이사 준비. AI-CAD가 집 PC를 떠나 회사 PC로도 가야 한다. 그래서 requirements.txt로 필요한 패키지 목록을 적고, setup.bat 하나로 설치가 되게 했다.

그런데 setup.bat을 돌리니 한글 안내가 깨져 나왔다. 윈도우 명령 창은 아직도 한글 앞에서 가끔 외국인이 된다. UTF-8 코드 페이지를 설정하니 그제야 "설치 완료"가 제대로 보였다. 이 한 줄 때문에 한참 들여다봤다.

마지막으로 CLAUDE.md에 회사 PC 첫 설정 공지를 넣었다. 새 PC에서 처음 여는 AI에게 "여기 오면 이것부터 해" 하고 쪽지를 남긴 셈이다.

이사 짐은 쌌다. 이제 새집에서 짐을 풀어 볼 차례.

**오늘의 한 줄:** 한글이 깨지면 코드 페이지부터 의심하자.

## 이날 커밋 요약

AI-CAD 저장소에 남긴 커밋 메시지를 그대로 옮겼습니다(업체·경로 이름만 일반 표현으로 바꿈).

- 회사 PC 이식용: requirements.txt와 setup.bat 추가
- setup.bat: 한글 메시지가 깨지지 않게 UTF-8 코드 페이지 설정
- CLAUDE.md: 회사 PC 첫 설정 공지 추가

## AI-CAD는

AI-CAD는 판금 전개, 도면 목록·도면 작업, SOLIDWORKS 3D↔2D 자동화를 한 창에서 다루는 개인용 설계 보조 프로그램입니다. Python과 PySide6로 만들었고, 2026년 11월 3일부터 18일까지 집 PC와 회사 PC를 오가며 Claude Code와 함께 개발했습니다. 다른 날 일지는 [AI-CAD 개발](/category/aicad/) 칸에서 볼 수 있습니다.
