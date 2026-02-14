# Project: Deep Tech Tok - 시각장애인 보행 보조 실시간 AI

이 프로젝트는 Mapillary Vistas 데이터셋을 활용하여 시각장애인의 보행 안전을 돕는 실시간 객체 인식 시스템을 구축하는 것을 목표로 합니다.

---

## 👥 팀원 및 역할 (R&R)
본 프로젝트는 각자의 브랜치에서 개별 개발 후 `dev` 브랜치에서 통합하는 방식으로 진행됩니다.

| 이름 | 직책 | 주요 역할 (Primary Focus) | 브랜치 |
| :--- | :--- | :--- | :--- |
| **박용재** | **팀장** |  | `feature/yongjae` |
| **전준성** | **팀원** |  | `feature/junsung` |
| **김나연** | **팀원** |  | `feature/nayeon` |

---

## 🛠️ 브랜치 전략 (Git Flow)
우리 팀은 효율적인 코드 관리와 충돌 방지를 위해 다음 전략을 따릅니다.

1. **`main`**: 최종 배포용 브랜치 (언제든 실행 가능한 상태 유지)
2. **`dev`**: 각자의 기능을 합치고 테스트하는 통합 브랜치 (기본 작업 베이스)
3. **`feature/이름`**: 개인별 기능 개발 브랜치
   - 작업 완료 후 `dev` 브랜치로 **Pull Request(PR)**를 보냅니다.
   - 최소 1명 이상의 리뷰(또는 팀장 승인) 후 Merge 합니다.

---

## 📊 데이터셋 및 모델 규칙 (Convention)
모든 팀원은 동일한 데이터셋 구조와 모델 환경을 공유합니다.

### 1. 기술 스택
- **Model**: YOLO11n (Nano)
- **Framework**: PyTorch, Ultralytics
- **Infrastructure**: Local PC / Laptop (RTX GPU 권장)

---

## ⚠️ 협업 시 주의사항
- **No Heavy Files**: `.pt` 가중치 파일이나 대용량 데이터셋 이미지는 절대 GitHub에 Push하지 않습니다. (공유 드라이브 활용)
- **Commit Message**: 
  - `[Feat]`: 새로운 기능 추가
  - `[Fix]`: 버그 수정
  - `[Docs]`: 문서 수정 (README 등)
  - `[Chore]`: 설정 변경
- **Code Style**: Python PEP 8 표준을 준수하며 가독성 있는 코드를 작성합니다.

---

## 📅 향후 일정 (Roadmap)
- **Step 1**: MVD 데이터를 YOLO 포맷으로 변환 및 소규모 학습 테스트
- **Step 2**: RTSP 스트리밍(iPhone) 연동 및 실시간 추론 지연 시간 최적화
- **Step 3**: 모델 경량화(Quantization) 및 최종 결과물 통합
