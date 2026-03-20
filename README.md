# HandTracking_study
Google MediaPipe를 활용한 실시간 손 트래킹 웹 애플리케이션입니다.
 
## 기능
 
- 웹캠을 통한 **실시간 손 감지** (최대 2개)
- 21개 랜드마크 포인트를 손가락별 색상으로 시각화
- 제스처 인식 (주먹, 브이, 펼친 손 등)
- FPS, 좌/우 손 판별, 3D 좌표 표시
 
## 실행 방법
 
### Google Colab
1. `MediaPipe_Hand_Tracking_v3.ipynb`를 Colab에서 열기
2. 셀을 순서대로 실행
3. iframe 내 **▶ 시작** 버튼 클릭
 
### 로컬 브라우저
1. `hand_tracking_standalone.html` 다운로드
2. Chrome/Edge에서 파일 열기
3. 카메라 권한 허용
 
## 기술 스택
 
- [MediaPipe Tasks Vision](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) (JS/Python)
- HTML5 Canvas + WebCam API
- Google Colab (`serve_kernel_port_as_iframe`)

- <img width="1375" height="781" alt="스크린샷 2026-03-21 오전 3 01 31" src="https://github.com/user-attachments/assets/db13a349-84c3-45b2-8c61-1b39e7e4d51c" />
