## 1. Next

- [참고](https://nextjs.org/docs/getting-started)

## 2. TypeScript

- [참고](https://nextjs.org/docs/basic-features/typescript)

## 3. eslint, prettier config

- [eslint](https://github.com/yjkwon07/urTweet/blob/main/front/.eslintrc.js)

## 4. Naming

- event handler naming => `handle[action][target]`
- interface naming => `대문자로 명사`
- props naming
  - api에서 받은 복수 데이터: `[api 받은 데이터]ListData`
  - api에서 받은 단수 데이터: `[api 받은 데이터]Data`
  - 일반 복수 데이터: `[해당 데이터]List`
  - 일반 데이터: `[해당 데이터]`
  - boolean 데이터: `is[Action]`
- File naming

## 5. Configuration Management

- Pull Request merge Rules
  - front
    - 프론트 관련 페이지 기능 브런치  
  - back
    - 백엔드 관련 기능 브런치
  - main
    - 배포 대상 브런치
  - release
    - front와 back을 합친 release 브런치를 만들고 package 업데이트 및 `README.md` 업데이트
- Commit Message Rules (or Convention)
- Branch Strategy

## 참고

- [1. Development Environment Setup](https://jbee.io/react/react-1-development-environment-setup/)