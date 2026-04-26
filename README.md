# CLI 101

브라우저에서 동작하는 인터랙티브 커맨드라인 학습 환경.
44bits.io의 [Linux/Mac 커맨드라인 입문 가이드](https://www.44bits.io/ko/post/linux-and-mac-command-line-survival-guide-for-beginner)를 기반으로 한 가상 셸 시뮬레이터.

## 구성
- **단일 HTML 파일** (`index.html`) — 외부 의존성은 xterm.js, Pretendard 폰트뿐
- **3단 레이아웃** — 목차(25%) · 본문(37%) · 터미널(38%)
- **가상 파일시스템** — 학습용 파일/디렉터리가 미리 준비됨
- **31개 레슨** — 원글 32개 섹션을 학습 단위로 재구성

## 지원하는 명령어
`pwd` `cd` `ls` `mkdir` `touch` `cp` `mv` `rm` `echo` `cat` `head` `tail`
`grep` `sort` `wc` `uniq` `rev` `tree` `tee`
`env` `printenv` `export` `unset` `which` `type`
`history` `man` `help` `clear`
`jobs` `bg` `fg` `sleep` `kill`
`nano` `vim` `vi` `emacs` (탈출 학습용)
`whoami` `hostname` `uname` `date` `true` `false` `exit`

## 셸 기능
- 파이프 `|`, 리다이렉트 `>` `>>` `<` `2>` `2>&1`
- 변수 치환 `$VAR` `${VAR:-default}` `$((수식))` `$(명령)`
- Tab 자동완성 (명령어 + 파일 경로)
- 히스토리: ↑↓, `!!`, `!N`, `Ctrl+R` (역방향 검색)
- 편집 단축키: `Ctrl+A/E/U/K/W/L`, `Alt+←/→`
- `Ctrl+C` (SIGINT), `Ctrl+Z` (SIGSTOP), `Ctrl+D` (EOF)
- vim/nano/emacs 첫 화면 시뮬레이션 (탈출 학습)

## 실행

정적 파일 하나라 어떤 정적 호스트에서도 동작합니다.

```bash
# 로컬에서
python3 -m http.server 8000
# 또는
npx serve
```

브라우저에서 `http://localhost:8000` 열기.

## 라이선스
MIT
