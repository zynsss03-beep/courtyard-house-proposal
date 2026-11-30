# 중정형 25평 단층 주택 설계 제안서

고객 제안용 웹사이트입니다. 3D 평면 모델, 평면·입면·단면도, 공간 이미지, 마감재, 견적이 한 페이지에 들어 있습니다.

**사이트 주소:** https://zynsss03-beep.github.io/courtyard-house-proposal/

## 내용을 수정해서 다시 배포하는 방법

1. 이 저장소의 **Add file → Upload files** 를 누릅니다.
2. 수정한 `index.html` 을 끌어다 놓습니다. (파일 이름은 반드시 `index.html`)
3. **Commit changes** 를 누릅니다.
4. 자동으로 배포가 시작되고, 1~2분 뒤 사이트에 반영됩니다.

배포 상태는 **Actions** 탭에서 확인할 수 있습니다. 초록색 체크가 뜨면 배포 완료입니다.
저장소를 수정하지 않고 다시 배포만 하고 싶다면 **Actions → Deploy to GitHub Pages → Run workflow** 를 누르세요.

## 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 사이트 전체 (이미지와 3D 라이브러리 포함, 파일 1개로 동작) |
| `.github/workflows/deploy.yml` | main 브랜치에 올릴 때마다 GitHub Pages로 자동 배포 |

## 참고

- 3D 모델은 평면도를 바탕으로 만든 개념 모델입니다. 세부 치수는 실시설계 단계에서 확정됩니다.
- 견적은 참고용 연습 단가 기준입니다.
- 무료 GitHub Pages는 저장소가 Public이어야 하며, 주소를 아는 사람은 누구나 볼 수 있습니다.
