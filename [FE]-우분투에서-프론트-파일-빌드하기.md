### 1. .env.production 파일을 FE/에 위치시키기
- .env.production는 환경변수 파일로 슬랙, gist 등으로 공유할 예정입니다.

### 2. nodejs 설치하기

```bash
curl -sL https://deb.nodesource.com/setup_12.13 | sudo -E bash -
sudo apt-get install -y nodejs
node -v //12.13.1이면 ok
```

### 3. yarn(node package 관리 도구) 설치하기

```bash
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt update && sudo apt install yarn
yarn --version  // 1.22.4이면 ok
```

### 4. 프로젝트에서 사용한 패키지 설치 및 빌드파일 생성하기

```bash
yarn install
yarn build
```

- yarn build 이후에 `dist/` 에 빌드 결과물이 생성됩니다.
- 참고: yarn build는 `rm -rf dist/ && webpack --env=prod` 명령어의 약어 개념입니다.

### 참고

- [https://github.com/nodesource/distributions/blob/master/README.md](https://github.com/nodesource/distributions/blob/master/README.md)
- [https://classic.yarnpkg.com/en/docs/install/#debian-stable](https://classic.yarnpkg.com/en/docs/install/#debian-stable)