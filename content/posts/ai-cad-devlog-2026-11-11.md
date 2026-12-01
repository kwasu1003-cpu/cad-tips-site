---
title: AI-CAD 개발일지 11/11 — 회사 PC로 옮길 준비
description: AI-CAD 개발일지. 회사 PC에서도 돌리려고 requirements.txt와 setup.bat을 만들고, 설치 안내 한글이 깨지는 문제를 UTF-8 코드 페이지로 고쳤다.
date: 2026-11-11
category: aicad
tags: AI-CAD, 개발일지, 판금 전개, Claude Code, 파이썬
slug: ai-cad-devlog-2026-11-11
---

집 PC에서만 돌던 걸 회사 PC로 옮기려고 준비했다.

필요한 파이썬 패키지를 requirements.txt에 적고, setup.bat 하나만 실행하면 설치되게 했다. 프로그래밍을 모르는 사람도 더블클릭만 하면 되게 하는 게 목표였다.

그런데 setup.bat을 돌리니 한글 안내 문구가 다 깨져서 나왔다. 윈도우 명령 창이 기본으로 한글 코드 페이지를 쓰는데 배치 파일은 UTF-8로 저장돼 있어서 생긴 문제다. 배치 파일 맨 앞에서 UTF-8 코드 페이지로 바꾸게 하니 제대로 나왔다. 배치 파일에 한글을 쓸 일이 있으면 이것부터 확인하는 게 좋다.

마지막으로 회사 PC에서 처음 열 때 무엇부터 해야 하는지 프로젝트 안내 파일에 적어 뒀다.

## 한 것

- requirements.txt와 setup.bat (회사 PC 설치용)
- setup.bat 한글 깨짐: UTF-8 코드 페이지 설정
- 회사 PC 첫 설정 안내

---

AI-CAD는 판금 전개, 도면 정리, SOLIDWORKS 3D↔2D 일을 한 창에서 하려고 만들고 있는 개인용 프로그램입니다(Python·PySide6, Claude Code와 같이 작업). 다른 날 일지는 [AI-CAD 개발](/category/aicad/)에 모아 두었습니다.
