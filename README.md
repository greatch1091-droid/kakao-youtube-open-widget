# 카카오톡 유튜브 외부 브라우저 열기 위젯

## 목적

카카오톡 버튼 → Notion 공개 페이지 → Notion 안에 임베드된 위젯 → 유튜브 영상을 외부 브라우저로 열기 시도

## 관리자 사용법

유튜브 영상에서 `공유` 버튼을 누르고 링크를 복사합니다.

예:

```txt
https://youtu.be/abc123
```

Notion에 임베드된 위젯 주소의 `u=` 뒤에 그대로 붙여넣습니다.

예:

```txt
https://YOUR_ID.github.io/kakao-youtube-open-widget/?u=https://youtu.be/abc123
```

## 권장 링크 형식

유튜브 공유 버튼에서 나오는 짧은 링크를 권장합니다.

```txt
https://youtu.be/abc123
```

긴 링크도 대체로 동작하도록 만들었지만, 관리자 실수를 줄이려면 짧은 공유 링크가 가장 좋습니다.

## GitHub Pages 배포 방법

1. GitHub에서 새 저장소를 만듭니다.
   - 예: `kakao-youtube-open-widget`
2. 이 폴더의 `index.html` 파일을 저장소에 업로드합니다.
3. 저장소 Settings → Pages로 이동합니다.
4. Branch를 `main`, folder를 `/root`로 선택하고 저장합니다.
5. 배포 주소가 생성됩니다.

예상 주소:

```txt
https://YOUR_ID.github.io/kakao-youtube-open-widget/
```

## Notion 임베드 방법

1. Notion 공개 안내 페이지를 엽니다.
2. `/embed`를 입력합니다.
3. 아래 형식의 주소를 넣습니다.

```txt
https://YOUR_ID.github.io/kakao-youtube-open-widget/?u=https://youtu.be/이번주영상
```

4. 카카오톡 버튼 주소는 Notion 공개 페이지 주소로 고정합니다.

## 주의

`kakaotalk://web/openExternal?url=` 방식은 공식 보장 기능이 아니므로, 일부 환경에서는 작동하지 않을 수 있습니다. 그래서 위젯에 `영상 주소 복사하기`와 수동 안내를 함께 넣었습니다.
