---
title: AutoCAD LT 2024 리습, 되는 것과 안 되는 것 (vla 함수·DCL·자동 로드·엑셀 연동)
description: AutoCAD LT 2024부터 쓸 수 있게 된 리습(AutoLISP)에서 되는 기능과 안 되는 기능을 표로 정리했습니다. vla 함수, DCL 대화상자, 시작할 때 자동 로드(acadltdoc.lsp), 엑셀 연동이 안 되는 이유와 대신 쓰는 방법까지 담았습니다.
date: 2026-12-07
category: lisp
tags: AutoCAD LT 2024, 리습, AutoLISP, acadltdoc.lsp, vla
slug: autocad-lt-2024-lisp-support
hold: "> 확인 필요:" 줄 남음(회사 LT에서 vla-get-name 결과 적기) — 주인 확인 후 지움
---

AutoCAD LT는 오랫동안 리습(AutoLISP)을 못 썼습니다. **2024 버전부터 LT에서도 리습을 쓸 수 있게 되었는데**, 정식 AutoCAD와 완전히 같지는 않습니다. 인터넷에서 받은 리습이 LT에서 안 돌아가는 경우 대부분은 이 차이 때문입니다. 이 글에서는 LT 2024 리습에서 되는 것과 안 되는 것을 표로 정리하고, 안 될 때 대신 쓰는 방법까지 적습니다. 내용은 Autodesk의 AutoCAD LT 2024 도움말과 새 기능 안내를 바탕으로 했습니다.

## 먼저 버전 확인

| 버전 | 리습 |
|---|---|
| AutoCAD LT 2023 이하 | 안 됨 (별도 추가 프로그램 없이는) |
| AutoCAD LT 2024 이상 (Windows) | 됨 |

LT 2023 이하라면 이 글의 내용이 해당되지 않습니다. 메뉴의 **도움말 > AutoCAD LT 정보**에서 버전을 확인할 수 있습니다.

## 되는 것

| 기능 | LT 2024 | 메모 |
|---|---|---|
| `.lsp` 불러오기 (APPLOAD) | 됨 | 관리 탭 > 응용 프로그램 로드 |
| 파일 끌어다 놓기로 불러오기 | 됨 | 탐색기에서 도면 창으로 |
| 시작하기 세트(Startup Suite) | 됨 | APPLOAD 창의 "내용" 버튼 |
| `.fas`·`.vlx` (컴파일된 리습) | 됨 | 불러오기만, 만들기는 안 됨 |
| DCL 대화상자 | 됨 | 리습으로 입력 창 만들기 |
| `command`·`entget`·`ssget` 같은 기본 함수 | 됨 | 대부분의 도면 편집 리습 |
| 스크립트(.scr) | 됨 | 리습 전부터 되던 기능 |

## 안 되거나 다른 것

| 기능 | LT 2024 | 대신 쓰는 방법 |
|---|---|---|
| `acaddoc.lsp`·`acad.lsp` 자동 로드 | 이름이 다름 | **`acadltdoc.lsp`·`acadlt.lsp`** 로 만든다 |
| 엑셀·워드 연동 (`vlax-get-or-create-object` 등) | 안 됨 | CSV 파일로 주고받기 |
| Visual LISP 편집기 (`VLIDE`) | 없음 | 메모장·VS Code로 편집 |
| Express Tools와 `acet-` 함수 | 없음 | 해당 기능을 직접 짜거나 다른 루틴 사용 |
| 3D 솔리드·표면 만들기 | 안 됨 | LT 자체가 3D 모델링 미지원 |
| ObjectARX·.NET 프로그램이 내놓는 함수 | 안 됨 | — |

### 자동 로드 파일 이름이 다릅니다

정식 AutoCAD에서는 `acaddoc.lsp`에 리습을 적어 두면 도면을 열 때마다 불러옵니다. LT는 이 파일을 읽지 않고 **`acadltdoc.lsp`** 를 읽습니다. 프로그램을 켤 때 한 번만 읽는 `acad.lsp`도 LT에서는 `acadlt.lsp`입니다. 두 파일은 설치할 때 생기지 않으니 직접 만들어서 지원 파일 검색 경로(옵션 > 파일)에 들어 있는 폴더에 넣습니다.

```lisp
;; acadltdoc.lsp : 도면을 열 때마다 내 리습을 불러온다
(load "D:/lisp/rectwh.lsp" nil)     ; nil: 파일이 없어도 오류 없이 넘어감
(load "D:/lisp/savedxf.lsp" nil)
(princ)
```

경로는 `/` 또는 `\\`(역슬래시 두 개)로 씁니다. 역슬래시 하나만 쓰면 리습이 특수 문자로 읽어서 파일을 못 찾습니다.

### 엑셀 연동은 CSV로 돌아갑니다

정식 AutoCAD 리습에서는 `vlax-get-or-create-object "Excel.Application"`으로 엑셀을 직접 열어 표를 읽고 씁니다. LT는 **다른 프로그램(엑셀·워드 등)을 부르는 기능을 막아 두었습니다.** 그래서 이런 리습은 엑셀을 여는 줄에서 `nil`이 돌아오고 멈춥니다.

대신 CSV 파일을 쓰면 됩니다. 리습의 기본 파일 함수(`open`·`write-line`·`read-line`)는 LT에서도 되니까, 도면 정보를 CSV로 쓰고 엑셀에서 열면 됩니다.

```lisp
;; TXT2CSV : 고른 문자들의 내용과 위치를 CSV로 저장한다
(defun c:TXT2CSV (/ ss f i ent pt fname)
  (setq ss (ssget '((0 . "TEXT"))))
  (if ss
    (progn
      (setq fname (strcat (getvar "DWGPREFIX") "문자목록.csv"))
      (setq f (open fname "w"))
      (write-line "내용,X,Y" f)
      (setq i 0)
      (repeat (sslength ss)
        (setq ent (entget (ssname ss i))
              pt  (cdr (assoc 10 ent)))
        (write-line (strcat (cdr (assoc 1 ent)) ","
                            (rtos (car pt) 2 2) ","
                            (rtos (cadr pt) 2 2)) f)
        (setq i (1+ i)))
      (close f)
      (princ (strcat "\n" (itoa i) "개 저장: " fname))))
  (princ)
)
```

예를 들어 문자 3개(`A-01` 위치 100,50 / `A-02` 위치 250,50 / `B-01` 위치 100,180)를 고르면 CSV는 아래처럼 4줄이 됩니다.

```
내용,X,Y
A-01,100.00,50.00
A-02,250.00,50.00
B-01,100.00,180.00
```

엑셀에서 한글이 깨지면 엑셀의 **데이터 > 텍스트/CSV에서** 가져오기로 열고 인코딩을 바꿔 보세요. 문자 내용에 쉼표가 들어 있으면 칸이 밀리니, 그런 도면이라면 구분자를 탭으로 바꿉니다.

## vla 함수는 되나요?

`vla-`·`vlax-` 로 시작하는 함수(ActiveX)는 자료마다 말이 다릅니다. LT 2024 개발자 도움말은 **엑셀 같은 다른 프로그램을 부르는 몇 가지 함수만 빼고 대부분 된다**고 적고 있고, 예전 개발자 참조 문서에는 LT에서 안 된다고 남아 있습니다.

> 확인 필요: 회사 AutoCAD LT 2024에서 `(vl-load-com)` 다음 `(vla-get-name (vla-get-activedocument (vlax-get-acad-object)))`를 명령줄에 입력해 도면 이름이 나오는지 직접 확인하고 결과를 이 절에 적는다.

어느 쪽이든 받은 리습이 안 돌아가면 명령줄 오류 메시지에서 `no function definition: VLA-...` 같은 줄을 찾아보면 됩니다. 그 함수가 LT에서 막힌 것입니다.

## 정리

- 리습은 AutoCAD LT 2024부터 됩니다. 불러오기·시작하기 세트·DCL·컴파일된 리습 불러오기까지 됩니다.
- 자동 로드 파일은 `acaddoc.lsp`가 아니라 `acadltdoc.lsp`입니다.
- 엑셀 직접 연동·VLIDE·Express Tools는 안 되니 CSV와 일반 편집기로 대신합니다.

다음 글에서는 도면의 축척을 자동으로 맞추는 방법을 정리합니다.
