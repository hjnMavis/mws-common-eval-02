# 모바일/웹서비스 프로젝트 공통평가 02 — YOLOv5 Edge 검출 결과를 포토블로그로 전송

**황준하 (2020104091) · 2026-12-08 기준**

| 폴더/파일 | 내용 |
|---|---|
| `YOLOv5/` | Edge Client. ultralytics/yolov5 (commit 2e701cb) 원본을 첫 커밋으로 두고, 다음 커밋에서 `changedetection.py` 추가와 `detect.py` 수정(`# added` 표시) |
| `PhotoBlogServer/` | Django 포토블로그 서버. Edge 가 `POST /api_root/Post/` (헤더 `Authorization: JWT <token>`)로 게시 |
| `PhotoViewer/` | Android 클라이언트. 검출 이미지 목록·상세(검출 객체·신뢰도 표시) |
| `모바일웹서비스 프로젝트_공통평가 02_수행 결과 보고서.docx` | 수행 결과 보고서 |

클라우드 서버: https://jun92.pythonanywhere.com

## 실행

```bash
# 서버
cd PhotoBlogServer && .venv/bin/python manage.py runserver 0.0.0.0:8000

# Edge (가중치 yolov5s.pt 는 첫 실행 시 자동 다운로드)
cd YOLOv5
python -m venv .venv && .venv/bin/pip install -r requirements-edge.txt
export EDGE_API_HOST=http://127.0.0.1:8000 EDGE_API_USER=<계정> EDGE_API_PASSWORD=<비밀번호>
.venv/bin/python detect.py --weights yolov5s.pt --source 0 --cd-mode lecture --target-class all   # ch08 규칙 그대로
.venv/bin/python -m unittest discover -s edge_tests                                               # 13 tests
```

수정 전 원본은 `git show dcca345:YOLOv5/detect.py` 로 볼 수 있습니다.
비밀번호·토큰·DB·업로드 이미지·가중치(`*.pt`)는 저장소에 넣지 않았습니다.
