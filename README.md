# 이승준 포트폴리오

중부대학교 정보보호학과 2학년 이승준의 포트폴리오 사이트입니다.
이번 학기에 공부한 것, 따로 공부하고 있는 것, 앞으로 배울 것을 정리했습니다.

- 사이트 주소: https://sjunlee0116.github.io
- 구성: `index.html` 파일 하나 (HTML + CSS, 별도 빌드 과정 없음)

## GitHub Pages로 배포하기

### 방법 1. 웹사이트에서 올리기 (git 명령어 없이)

1. GitHub에서 **New repository**를 누릅니다.
2. Repository name을 `sjunlee0116.github.io`로 정확히 입력하고 **Public**으로 만듭니다.
3. 만들어진 저장소에서 **Add file → Upload files**를 누르고 `index.html`과 `README.md`를 끌어다 놓은 뒤 **Commit changes**를 누릅니다.
4. **Settings → Pages**에서 Source가 **Deploy from a branch**, Branch가 **main / (root)** 인지 확인하고 아니면 맞춰서 **Save**를 누릅니다.
5. 1~2분 뒤 https://sjunlee0116.github.io 에 접속하면 사이트가 보입니다.

### 방법 2. git 명령어로 올리기

GitHub에서 `sjunlee0116.github.io` 저장소를 빈 상태(README 추가 없이)로 먼저 만든 다음, 이 폴더에서 실행합니다.

```bash
git init
git add .
git commit -m "포트폴리오 사이트 첫 배포"
git branch -M main
git remote add origin https://github.com/sjunlee0116/sjunlee0116.github.io.git
git push -u origin main
```

그다음 방법 1의 4~5번과 같이 Pages 설정을 확인합니다.

## 내용 수정하기

`index.html`을 메모장이나 VS Code로 열어 글자를 고친 뒤 다시 올리면 됩니다.

```bash
git add .
git commit -m "내용 수정"
git push
```

푸시하고 1~2분 뒤 사이트에 반영됩니다.
