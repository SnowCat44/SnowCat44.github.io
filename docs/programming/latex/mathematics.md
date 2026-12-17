# 수학 (Mathematics)

***상태: 작성 중 · 최종 수정일: 2026. 12. 17.***

문서에 간단한 수학 공식이 몇 개만 필요하다면, 기본 LaTeX에 필요한 도구가 대부분 갖춰져 있다. 복잡한 공식이 많이 포함된 과학 문서를 작성한다면, `amsmath` 패키지가 기본 LaTeX에서 제공하는 것보다 더 강력하고 유연한 여러 새 명령어를 도입해 준다. `mathtools` 패키지는 `amsmath`의 몇몇 결함을 수정하고, amsmath에 유용한 설정, 기호, 환경(environments)을 추가한다. 둘 중 어느 패키지든 사용하려면,
```
\usepackage{amsmath}
```
또는
```
\usepackage{mathtools}
```
을 문서의 프리앰블(preamble, 문서 서두 설정)에 포함시키면 된다. `mathtools` 패키지는 `amsmath` 패키지를 불러오므로, `mathtools`를 사용한다면 프리앰블에 `\usepackage{amsmath}`를 쓸 필요가 없다.


## 수학 환경 (Mathematics environments)

LaTeX는 텍스트가 언제 수학적인지를 알아야 한다. LeTeX는 수학 표기법을 일반 텍스트와 다르게 조판하기 때문이며 이를 위해 특별한 환경들이 선언되어 있다.

- **text** - text 공식은 인라인(inline)으로, 즉 그것이 선언된 본문 안에 표시된다.
- **displayed** - displayed 공식은 그 자체로 한 줄을 차지한다.

수학은 특별한 환경을 필요로 하므로, 표준적인 방식으로 사용할 수 있는 적절한 환경 이름들이 존재하고, 다음 표는 공식을 선언하기 위한 몇 가지 편리한 약식 표기(shorthands)를 요약한 것이다.

| 유형 | 인라인 공식 | 디스플레이 수식 | 디스플레이 & 자동 번호가 매겨지는 수식 |
|:---|:---|:---|:---|
|환경|`math`|`displaymath`|`equation`|
|LaTeX 약식 표기|`\(...\)`|`\[...\]`|
|TeX 약식 표기|`$...$`|`$$...$$`|
|비고|||`equation*`은 번호 매기기를 억제하지만,<br>amsmath가 필요|

**권장 사항**: `$$...$$`의 사용은 피해야 한다. 특히 AMS-LaTeX 매크로와 함께 쓸 때 문제를 일으킬 수 있기 때문이다. 게다가 문제가 발생하더라도 오류 메시지가 도움이 되지 않을 수 있다.

`equation*` 환경과 `displaymath` 환경은 기능적으로 동일하다.

텍스트를 일반적으로 입력하고 있다면 텍스트 모드(text mode)에 있다고 하고, 위에서 소개한 환경 내에서 입력하고 있다면 수학 모드(math mode)에 있다고 한다. 수학 모드는 텍스트 모드와 비교해 몇 가지 차이점이 있다:

1. 대부분의 공백과 줄바꿈은 아무런 의미가 없다. 모든 공백은 수학 표현식으로부터 논리적으로 도출되거나, `\quad`같은 특수 명령어로 지정해야 하기 때문이다.
2. 빈 줄은 허용되지 않는다. 공식 하나당 문단은 하나뿐이다.
3. 각 글자는 변수의 이름으로 간주되며 그렇게 조판된다. 공식 안에 일반 텍스트를 조판하고 싶다면, 전용 명령어를 사용해 텍스트를 입력해야 한다.

### 텍스트 블록 안에 "displayed" 수식 넣기
`lim`이나 `sum`같은 일부 연산자가 특정 수학 환경(`$......$`를 말함) 안에서 올바르게 표시되도록 하려면, 환경 안에 `displaystyle` 클래스(class)를 쓰는 것이 편리할 수 있다. 이렇게 하면 줄이 더 높아질 수 있지만, 일부 수학 연산자에서의 지수와 첨자가 올바르게 표시된다. 예를 들어, `$\sum$`은 더 작은 $\sum$을 출력하고, `$\displaystyle \sum$`을 수식에서처럼 더 큰 $\displaystyle\sum$을 출력한다.

**[note 1]** 프리엠블, 즉 `\begin{document}` 앞에 `\everymath{displaystyle}`을 선언하면 모든 수학 환경에 이 동작을 강제로 적용할 수 있다.

## 기호 (Symbols)

다음은 키보드에서 바로 입력할 수 있는 기호들의 모음이다:
```
+ - = ! / ( ) [ ] < > | ' : *
```
위에 나열된 것 외의 기호를 표시하려면 각각 별도의 명령어를 입력해야 한다.

## 그리스 문자 (Greek letters)

그리스 문자는 수학에서 흔히 사용되며, *수학 모드(math mode)* 에서 입력하기 매우 쉽다. 백슬래시(backslash, \\) 뒤에 문자의 이름을 입력하기만 하면 된다. 첫 글자가 소문자이면 소문자 그리스 문자가 나오고, 첫 글자가 대문자이면(첫 글자만 대문자인 경우) 대문자 그리스 문자가 나온다. 일부 대문자 그리스 문자는 라틴 문자와 똑같이 생겼기 때문에 LaTex에서 제공하지 않는다(예: 대문자 *Alpha*와 *Beta*는 각각 그냥 "A"와 "B"이다). 소문자 epsilon, theta, kappa, phi, pi, rho, sigma는 두 가지 버전으로 제공된다. 대체 버전, 즉 변형(variant) 버전은 문자 이름 앞에 "var"를 붙혀서 만든다.

| 기호 | 명령어 | | 기호 | 명령어 |
|:---|:---|-|:---|:---|
| $\mathrm{A}$, $\alpha$ | `A`, `\alpha` | | $\mathrm{N}$, $\nu$ | `N`, `\nu` |
| $\mathrm{B}$, $\beta$ | `B`, `\beta` | | $\Xi$, $\xi$ | `\Xi`, `\xi` |
| $\Gamma$, $\gamma$ | `\Gamma`, `\gamma` | | $\mathrm{O}$, $o$ | `O`, `o` |
| $\Delta$, $\delta$ | `\Delta`, `\delta` | | $\Pi$, $\pi$, $\varpi$ | `\Pi`, `\pi`, `\varpi` |
| $\mathrm{E}$, $\epsilon$, $\varepsilon$ | `E`, `\epsilon`, `\varepsilon` | | $\mathrm{P}$, $\rho$, $\varrho$ | `P`, `\rho`, `\varrho` |
| $\mathrm{Z}$, $\zeta$ | `Z`, `\zeta` | | $\Sigma$, $\sigma$, $\varsigma$ | `\Sigma`, `\sigma`, `\varsigma` |
| $\mathrm{H}$, $\eta$ | `H`, `\eta` | | $\mathrm{T}$, $\tau$ | `T`, `\tau` |
| $\Theta$, $\theta$, $\vartheta$ | `\Theta`, `\theta`, `\vartheta` | | $\mathrm{Y}$, $\Upsilon$, $\upsilon$ | `Y`, `\Upsilon`, `\upsilon` |
| $\mathrm{I}$, $\iota$ | `I`, `\iota` | | $\Phi$, $\phi$, $\varphi$ | `\Phi`, `\phi`, `\varphi` |
| $\mathrm{K}$, $\kappa$, $\varkappa$ | `K`, `\kappa`, `\varkappa` | | $\mathrm{X}$, $\chi$ | `X`, `\chi` |
| $\Lambda$, $\lambda$ | `\Lambda`, `\lambda` | | $\Psi$, $\psi$ | `\Psi`, `\psi` |
| $\mathrm{M}$, $\mu$ | `M`, `\mu` | | $\Omega$, $\omega$ | `\Omega`, `\omega` |

## 연산자 (Operators)

연산자(operator)는 단어로 쓰이는 함수이다. 예를 들어 삼각함수(sin, cos, tan), 로그와 지수(log, exp), 극한(lim), 그리고 대각합(trace)과 행렬식(determinant)(tr, det) 등이 있다.

**Functions**

| 기호 | 명령어 |
|:-----|:-------|
| $\sin$, $\cos$, $\tan$ | `\sin`, `\cos`, `\tan` |
| $\log$, $\exp$ | `\log`, `\exp` |
| $\lim$, $\lim_{x \to 0}$ | `\lim`, `\lim_{x \to 0}` |
| $\operatorname{tr}$ | `\operatorname{tr}` |
| $\det$ | `\det` |