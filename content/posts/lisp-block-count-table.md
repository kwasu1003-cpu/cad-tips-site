---
title: 리습으로 도면 안 블록 개수 세어 표로 뽑기 (명령행 표·CSV·엑셀 단가)
description: 도면에 들어간 볼트·너트·힌지 같은 블록을 이름별로 세어 명령행에 표로 보여 주고, CSV 파일로 저장해 엑셀에서 단가를 붙이는 LISP를 기본 AutoLISP 함수만으로 만듭니다. 동적 블록·외부 참조 주의점도 정리했습니다.
date: 2026-12-18
category: lisp
tags: LISP, 블록 개수, CSV, CADian, AutoCAD LT, 부품 수량
slug: lisp-block-count-table
---

조립도에 볼트가 몇 개 들어갔는지, 힌지는 몇 개인지 세려고 도면을 확대해 가며 손가락으로 짚어 본 적이 있을 겁니다. 블록으로 그려 둔 부품이라면 LISP 한 번으로 이름별 개수를 뽑을 수 있습니다. 이 글에서는 블록 이름별 개수를 세어 명령행에 표로 보여 주는 명령, 고른 범위만 세는 명령, CSV 파일로 저장하는 명령을 만들고 그 CSV를 엑셀에 열어 단가를 붙이는 데까지 예제로 확인합니다. 코드는 `vl-` 계열 함수 없이 기본 AutoLISP 함수만 써서 CADian과 AutoCAD에서 같이 쓸 수 있게 했습니다. LISP 파일을 불러오는 방법은 [CADian에서 LISP 파일 불러와 실행하는 법](/posts/cadian-lisp-load/)을 참고하세요.

## 원리: 블록 참조는 INSERT 객체다

도면에 넣은 블록 하나하나는 `INSERT`라는 종류의 객체입니다. 그룹 코드 2에 블록 이름이 들어 있으니 다음 순서로 세면 됩니다.

1. `ssget "X"`로 도면 전체에서 `INSERT` 객체만 고른다.
2. 하나씩 `entget`으로 읽어 그룹 코드 2(블록 이름)를 꺼낸다.
3. `(이름 . 개수)` 짝으로 된 목록에 1씩 더한다.
4. 이름순으로 정렬해 보여 주거나 파일로 쓴다.

| 그룹 코드 | INSERT에서 뜻 | 이 글에서 쓰는 곳 |
|---|---|---|
| 0 | 객체 종류 (`"INSERT"`) | 블록만 고르는 필터 |
| 2 | 블록 이름 | 이름별로 셀 때 |
| 410 | 놓인 공간 (`"Model"` 또는 배치 이름) | 모형 공간만 셀 때 |

배치(종이 공간)에 넣은 도곽·표제란 블록까지 세지 않도록 410 필터로 모형 공간만 고릅니다.

## 공통 함수: 세기와 정렬

세 명령이 같이 쓰는 함수부터 만듭니다. 이름순 정렬은 `vl-sort` 대신 끼워 넣기 정렬을 직접 짰습니다. AutoLISP의 `<`는 문자열끼리도 비교할 수 있어서 이름 비교에 그대로 씁니다.

```lisp
;; BK-ADD : (이름 . 개수) 목록에서 name의 개수를 1 늘린다
(defun bk-add (name lst / pair)
  (if (setq pair (assoc name lst))
    (subst (cons name (1+ (cdr pair))) pair lst)   ; 있으면 개수 + 1
    (cons (cons name 1) lst)                       ; 없으면 새로 1개
  )
)

;; BK-INSERT / BK-SORT : 이름순 끼워 넣기 정렬
(defun bk-insert (item lst)
  (cond ((null lst) (list item))
        ((< (car item) (car (car lst))) (cons item lst))
        (t (cons (car lst) (bk-insert item (cdr lst))))
  )
)
(defun bk-sort (lst / out)
  (foreach x lst (setq out (bk-insert x out)))
  out
)

;; BK-COUNT : 선택 세트 ss의 블록을 이름별로 세어 정렬된 목록을 돌려준다
(defun bk-count (ss / i lst name)
  (setq i 0)
  (if ss
    (repeat (sslength ss)
      (setq name (cdr (assoc 2 (entget (ssname ss i)))))
      (if (wcmatch name "`**")              ; *U12 같은 익명 블록 이름
        (setq name "*익명(동적) 블록"))
      (setq lst (bk-add name lst)
            i   (1+ i))
    )
  )
  (bk-sort lst)
)

;; BK-PRINT : 목록을 명령행에 표로 보여 주고 합계를 낸다
(defun bk-print (lst / total)
  (setq total 0)
  (princ "\n블록 이름\t개수")
  (princ "\n--------------------")
  (foreach p lst
    (princ (strcat "\n" (car p) "\t" (itoa (cdr p))))
    (setq total (+ total (cdr p)))
  )
  (princ (strcat "\n합계: " (itoa (length lst)) "종 " (itoa total) "개"))
)
```

`wcmatch`에서 `*`는 "아무 글자나"라는 뜻이라 앞에 역따옴표(`` ` ``)를 붙여 진짜 별표 글자로 읽게 했습니다. 패턴 `` "`**" ``는 "별표로 시작하는 이름"입니다.

## 명령 1. BKCNT: 모형 공간 전체 세기

```lisp
(defun c:BKCNT (/ ss)
  (setq ss (ssget "X" '((0 . "INSERT") (410 . "Model"))))
  (if ss
    (bk-print (bk-count ss))
    (princ "\n모형 공간에 블록이 없습니다.")
  )
  (princ)
)
```

AutoCAD 정식판의 익스프레스 툴에는 `BCOUNT`라는 명령이 이미 있어서 이름이 겹치지 않게 `BKCNT`로 지었습니다.

### 예제

모형 공간에 아래처럼 블록이 들어간 조립도가 있다고 하겠습니다. `BKCNT`를 치면 명령행에 이렇게 나옵니다.

```
블록 이름	개수
--------------------
*익명(동적) 블록	3
BOLT_M10	24
HANDLE	2
HINGE	4
NUT_M10	24
WASHER_M10	48
합계: 6종 105개
```

검산해 보면 3 + 24 + 2 + 4 + 24 + 48 = 105개, 이름은 6종이라 합계 줄과 맞습니다. 정렬은 글자 코드 순이어서 별표(`*`)로 시작하는 익명 블록이 맨 위에 오고, `HANDLE`과 `HINGE`는 두 번째 글자 A가 I보다 앞이라 `HANDLE`이 먼저 나옵니다. 볼트·너트가 24개씩이고 와셔가 48개면 볼트 하나에 와셔 두 장을 끼운 구성과 맞는지도 이 표로 바로 볼 수 있습니다.

## 명령 2. BKSEL: 고른 범위만 세기

도면 한쪽의 부분 조립만 세고 싶을 때는 필터만 걸고 사용자가 고르게 합니다.

```lisp
(defun c:BKSEL (/ ss)
  (princ "\n셀 범위를 고르세요.")
  (setq ss (ssget '((0 . "INSERT"))))
  (if ss
    (bk-print (bk-count ss))
    (princ "\n고른 블록이 없습니다.")
  )
  (princ)
)
```

창으로 도면 전체를 끌어 잡아도 필터 때문에 선·문자는 빠지고 블록만 들어갑니다.

## 명령 3. BKCSV: CSV 파일로 저장하기

명령행 표는 보기만 할 때 좋고 수량을 다시 쓰려면 파일로 남기는 편이 낫습니다. 도면과 같은 폴더에 `도면이름_블록개수.csv`를 만듭니다.

```lisp
(defun c:BKCSV (/ ss lst dn path f)
  (setq ss (ssget "X" '((0 . "INSERT") (410 . "Model"))))
  (if (not ss)
    (princ "\n모형 공간에 블록이 없습니다.")
    (progn
      (setq lst  (bk-count ss)
            dn   (getvar "DWGNAME")                       ; 예: A-101.dwg
            path (strcat (getvar "DWGPREFIX")
                         (substr dn 1 (- (strlen dn) 4))  ; 확장자 .dwg 4글자 뺌
                         "_블록개수.csv"))
      (if (setq f (open path "w"))
        (progn
          (write-line "BLOCK,QTY" f)
          (foreach p lst
            (write-line (strcat "\"" (car p) "\"," (itoa (cdr p))) f))
          (close f)
          (princ (strcat "\n저장했습니다: " path)))
        (princ "\n파일을 만들 수 없습니다. 폴더 쓰기 권한을 확인하세요.")
      )
    )
  )
  (princ)
)
```

블록 이름에 쉼표가 들어 있어도 칸이 밀리지 않게 이름을 큰따옴표로 감쌌습니다. 도면 이름이 `A-101.dwg`면 `DWGNAME`은 9글자이고 끝의 `.dwg` 4글자를 빼면 `A-101` 5글자가 남습니다(9 − 4 = 5). 처음 한 번은 명령행에 찍힌 저장 경로를 눈으로 확인해 보세요.

엑셀에서 열었을 때 한글 블록 이름이 깨져 보이면 파일을 더블클릭해 열지 말고 데이터 → 텍스트/CSV에서 가져오기로 열면서 파일 원본(인코딩)을 바꿔 보세요.

## 엑셀에서 단가 붙이기

CSV를 열어 A열은 블록 이름, B열은 수량으로 두고 옆에 단가를 적습니다. 단가는 이 글에서 정한 예시 값입니다.

| 블록 이름 | 수량 | 단가(원) | 금액(원) |
|---|---|---|---|
| BOLT_M10 | 24 | 150 | 3,600 |
| NUT_M10 | 24 | 50 | 1,200 |
| WASHER_M10 | 48 | 20 | 960 |
| HINGE | 4 | 3,500 | 14,000 |
| HANDLE | 2 | 4,800 | 9,600 |
| 합계 | | | 29,360 |

금액 열은 `=B2*C2`, 합계는 `=SUM(D2:D6)`입니다. 검산하면 24 × 150 = 3,600, 24 × 50 = 1,200, 48 × 20 = 960, 4 × 3,500 = 14,000, 2 × 4,800 = 9,600이고 다 더하면 3,600 + 1,200 + 960 + 14,000 + 9,600 = 29,360원입니다. 단가표를 다른 시트에 품번별로 모아 두었다면 단가 칸을 [XLOOKUP으로 품번 단가 찾기](/posts/excel-xlookup-vs-vlookup/) 방식으로 채우세요. 도면이 바뀌어 CSV를 다시 뽑아도 금액이 바로 따라옵니다. 익명(동적) 블록 줄은 무엇인지 알 수 없으니 단가표에서 빼고 따로 확인합니다.

## 이럴 때 개수가 안 맞는다

| 증상 | 까닭 | 대처 |
|---|---|---|
| `*U` 같은 이름이 따로 잡힌다 | 동적 블록의 크기·모양을 바꾸면 익명 블록으로 저장됨 | 이 글 코드에서는 "익명(동적) 블록"으로 묶어 개수만 보여 줌. 동적 블록은 원래 이름으로 따로 세어야 함 |
| 블록 안에 든 볼트가 안 세어진다 | `ssget "X"`는 맨 바깥 블록만 고름 | 부품을 블록 안에 겹쳐 넣지 말고 조립도에서는 낱개 블록으로 둠 |
| 모르는 이름이 하나 더 나온다 | 외부 참조(XREF)도 INSERT 객체 | 외부 참조 이름은 결과에서 눈으로 빼고 봄 |
| 배치의 도곽이 안 세어진다 | 410 필터로 모형 공간만 고름 | 의도한 동작. 배치까지 세려면 필터에서 `(410 . "Model")`을 뺌 |

## 정리

- 블록은 `INSERT` 객체이고 그룹 코드 2가 이름이라 `ssget "X"`로 모아 이름별로 세면 된다.
- `BKCNT`는 모형 공간 전체, `BKSEL`은 고른 범위, `BKCSV`는 CSV 파일로 저장한다.
- CSV에 단가를 붙이면 수량 × 단가로 부품 금액까지 한 장에서 나온다(예제 합계 29,360원).

다음 글에서는 AutoCAD 도면을 PDF로 출력할 때 선 굵기와 색을 맞추는 방법을 다룹니다.
