# 오르골 OOC 변환

캐릭터 채팅용 OOC 변환 사이트예요. OOC 문구를 캐릭터에게 보내 계이름·박자·빠르기·가사로 된 짧은 곡을 받고, 받은 답을 붙여넣으면 오르골에 종이 악보 띠가 감기며 곡이 연주돼요.

## 기능
- OOC 문구 자동 생성 (길이 8~32마디, 분위기, 가사, 곡 중간 빠르기 변화)
- 붙여넣은 답 자동 해석 (지문·대사·굵은 글씨가 섞여 있어도 계이름만 골라 읽음)
- 음색: 오르골 · 피아노(실제 녹음 샘플) · 8비트
- 빠르기 조절, 반복 재생, 끝 느려짐(태엽 풀림), 위치 이동
- 마디별 악보 보기 (박자가 맞지 않는 마디 표시)
- WAV 저장, 오르골 화면 영상 저장 (1920×1080, MP4 / 지원하지 않는 브라우저는 WEBM)
- 받은 곡은 이 브라우저(localStorage)에만 저장돼요. 서버는 없어요.

## 파일
```
index.html      사이트 전체 (HTML·CSS·JS 한 파일)
piano/*.mp3     피아노 녹음 샘플 21개
vendor/mp4-muxer.js  영상(MP4) 묶기 라이브러리
```

## 올리는 법 (GitHub Pages)
1. 이 폴더의 파일을 저장소에 그대로 올려요. `index.html`, `piano`, `vendor` 폴더가 같은 위치에 있어야 해요.
2. 저장소 Settings → Pages → Branch를 `main`, 폴더를 `/ (root)`로 정하고 저장해요.
3. 잠시 뒤 `https://<아이디>.github.io/<저장소이름>/` 에서 열려요.

`index.html`을 컴퓨터에서 더블클릭해 열면 피아노 샘플을 불러오지 못해요(브라우저 보안 때문). 그때 피아노는 비슷한 합성음으로 대신 연주돼요. 웹 주소로 열면 정상이에요.

## 사용한 외부 자료
- 글꼴: [Pretendard](https://github.com/orioncactus/pretendard) (SIL Open Font License 1.1), jsDelivr CDN으로 불러옴
- 피아노 샘플: [tonejs-instruments](https://github.com/Makefully-Studios/tonejs-instruments)의 `tonejs-instrument-piano-mp3` (MIT). 4.5초로 자르고 모노 112kbps로 다시 인코딩했어요.
- MP4 묶기: [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) v5.2.2 (MIT, Vanilagy).
