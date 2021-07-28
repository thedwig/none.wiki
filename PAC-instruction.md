
* `PAC*`: pointer authentication code generation
* `AUT*`: pointer authentication code verification
* `BLRA*` : authenticate-and-branch
* `LDRA*`: authenticate-and-load
* `RETA*` : authenticate-ad-return
* `RETAB`	; LR의 PAC 검증 (context = SP) 후 return LR

### 예제

PACIA x8, x9	; instruction key A로 x8의 PAC 계산 (x9는 tweak) 흠?
AUTIA x8, x9	; instruction key A로 x8의 PAC 계산, valid pointer는 다시 x8에 위치
`PACIAZ x8`	; instruction key A로 x8의 PAC 계산 (context = 0)
`BLRAA x8, x9`; x8의 PAC 검증 후 branch
