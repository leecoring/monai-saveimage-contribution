# MONAI SaveImage 버그 수정 기여 기록

의료 AI 오픈소스 MONAI에서 **영상 저장기의 설정이 다음 저장에 남는 문제**를 합성 데이터로 검증하고, 수정과 회귀 테스트를 준비해 공식 PR을 제출한 개인 기여 기록입니다. 조사·코드·테스트·문서 작성에는 OpenAI Codex의 도움을 받았습니다.

[공식 Issue #9242](https://github.com/Project-MONAI/MONAI/issues/9242) · [공식 PR #9243](https://github.com/Project-MONAI/MONAI/pull/9243) · [변경 코드](https://github.com/Project-MONAI/MONAI/pull/9243/changes) · [기여 commit](https://github.com/Project-MONAI/MONAI/commit/786f8f31e3d490dfe1c5b3764f1f45a621391b12)

| 항목 | 내용 |
|---|---|
| 진행 기간 | 2026-10-30 ~ 2026-10-31, 한국 시간 |
| 분야 | 의료영상 입출력, Python 버그 수정, 회귀 테스트 |
| 대상 | MONAI의 `SaveImage`, `SaveImaged` |
| 확인된 결과 | 공식 Issue와 PR 제출 완료 |
| 최신 반영 상태 | [PR 페이지](https://github.com/Project-MONAI/MONAI/pull/9243)에서 확인. 이 기록은 공식 반영 완료를 주장하지 않습니다. |

## 어떤 문제였나

같은 `SaveImage` 저장기로 **채널 축이 없는 영상**을 먼저 저장한 뒤 **채널 축이 있는 영상**을 저장하면, 앞선 저장의 설정이 남아 다음 영상을 잘못 해석할 수 있었습니다.

예를 들어 공간 크기가 `(2, 3, 4)`인 영상과, 같은 공간 크기에 채널 수 1을 표시한 `(1, 2, 3, 4)` 영상을 차례로 저장했습니다. 두 번째 영상은 24개 값을 모두 보존해야 했지만, 수정 전에는 6개 값만 파일에 남았습니다. 같은 두 번째 영상을 새 저장기로 저장하면 정상이어서, 이전 호출의 영향임을 확인할 수 있었습니다.

이 문제는 모델 학습과 관계가 없습니다. 채널 **개수**를 학습한 것이 아니라, 채널 축의 유무·위치를 나타내는 **설정값이 바뀐 채 남은 것**입니다. 실제 CT나 환자 데이터 대신 작은 숫자 배열을 사용했습니다.

| 비교 | 기대한 저장 결과 | 실제 확인 결과 |
|---|---|---|
| 새 저장기로 채널 있는 영상 저장 | `(2, 3, 4)`, 값 24개 | 정상, 모든 값 일치 |
| 채널 없는 영상을 저장한 뒤 재사용 | `(2, 3, 4)`, 값 24개 | 수정 전 `(1, 2, 3)`, 값 6개 |
| 수정 후 같은 저장기 재사용 | `(2, 3, 4)`, 값 24개 | 정상, 모든 값 일치 |

## 원인과 수정

원래 코드는 현재 영상에 채널 축이 없다고 판단하면, 저장기 자체가 보관하는 `self.data_kwargs["channel_dim"]`을 `None`으로 변경했습니다. 이 값이 다음 호출에도 남았습니다. `SaveImaged` 역시 여러 key에 같은 저장기를 사용하므로 영향을 받았습니다.

수정의 중심은 호출마다 별도 설정표를 만드는 것입니다.

```python
data_kwargs = self.data_kwargs.copy()
```

원본 설정은 유지하고, 현재 영상에 대한 판단과 실제 writer 호출에는 이 복사본을 사용하도록 연결했습니다. 채널 위치를 무조건 0으로 되돌리지 않으므로, 사용자가 지정한 채널 위치도 보존합니다.

변경 파일은 세 개입니다.

- `monai/transforms/io/array.py`: 호출별 설정 복사본 사용.
- `tests/transforms/test_save_image.py`: 저장기 재사용 회귀 테스트 6개 사례 추가.
- `tests/transforms/test_save_imaged.py`: 여러 key와 반복 호출 회귀 테스트 3개 사례 추가.

전체 수정은 [공식 PR의 diff](https://github.com/Project-MONAI/MONAI/pull/9243/changes)에서 볼 수 있습니다. 재현 코드는 [Issue 본문](https://github.com/Project-MONAI/MONAI/issues/9242)에 있습니다.

## 어떻게 검증했나

단순히 파일이 만들어지는지만 확인하지 않고, **저장한 NIfTI 파일을 다시 읽어 배열의 모양과 모든 값을 비교**했습니다.

| 검사 | 결과와 범위 |
|---|---|
| 같은 회귀 테스트 9개 | 원래 코드에서 모두 실패 → 수정 후 모두 통과 |
| 관련 기존 테스트를 포함한 검사 | 70개 중 52개 통과, 18개는 ITK 부재로 건너뜀. 통과한 52개에 새 테스트 9개가 포함됨 |
| Black · isort · Ruff · 저작권 헤더 | 저장소 전체 검사 통과 |
| Pyrefly | 저장소 설정 기준 0 errors. 781 suppressed, 72 warnings도 함께 보고됨 |
| pre-commit · DCO | 로컬 commit 검사 통과. 공개 PR에서도 DCO와 pre-commit.ci 통과를 확인 |
| 전체 통합·분산·다른 OS/Python 조합 | 로컬에서 실행하지 않음 |

검증 환경은 macOS 15.5 arm64, Python 3.14.7, PyTorch 2.15.0, NumPy 2.5.4, NiBabel 5.4.2입니다. 로컬 진단은 Codex가 도구로 실행했습니다. [정리한 검증 근거](evidence/verification.json)에는 개인 경로나 인증 정보를 넣지 않았습니다.

공식 개발 코드에 새 commit이 추가됐을 때도 변경 내용을 확인했습니다. 새 변경은 별도 기능의 내보내기 경로에 관한 것이었고, 갱신된 기반에서도 문제 재현과 수정 후 검사를 확인했습니다.

## 내가 맡은 부분과 도구의 도움

| 구분 | 역할 |
|---|---|
| 기여자 `leecoring` | 의료 AI 배경에서 기여 목표를 정하고, 원인과 해결을 학습해 한국어로 직접 설명했습니다. 환경 준비·계정 인증·공개 게시 명령을 실행하고, 검토본과 작성자 책임을 확인해 본인 계정으로 제출했습니다. |
| OpenAI Codex | 공식 코드와 중복 작업 조사, 합성 데이터 재현, 수정·테스트 코드 작성, 로컬 검사 실행, 영어 번역과 문서 정리를 도왔습니다. |
| 후보의 출처 | 친구가 제안한 버그 후보를 조사 출발점으로 사용했습니다. 친구와 공동 개발한 프로젝트는 아닙니다. |

공개 PR과 commit에도 AI 도움을 표시했습니다. 이 기록은 후보 검증부터 제출까지의 학습과 기여 과정이며, 제출자의 검토와 책임은 도구 사용으로 대체되지 않습니다.

## 배운 내용

- 영상 배열에서 공간 축과 채널 축을 구분하는 방법.
- 객체에 남는 설정과 한 번의 호출에만 적용할 설정의 차이.
- Python 딕셔너리의 복사와, 같은 설정표를 함께 가리키는 것의 차이.
- 수정 전 실패·수정 후 통과를 확인하는 회귀 테스트의 역할.
- Git의 branch·commit·fork·push와 GitHub의 Issue·PR 흐름.
- DCO, 출처·AI 도움 표시, 실행하지 못한 검사를 구분하는 기여자의 책임.

## 후속 과정

제출 후에는 GitHub의 자동 검사와 관리자 리뷰를 확인하고, 필요한 수정·검증·답변을 이어갑니다. 2026-10-31 00:16 한국 시간에 확인한 기록에서는 관리자 실행 승인이 필요한 검사와 사람 리뷰가 대기 중이었습니다. 최신 상태는 항상 공식 PR 링크를 기준으로 확인합니다.

이 저장소는 기여 과정을 설명하는 포트폴리오 문서입니다. MONAI 소스 전체는 [공식 저장소](https://github.com/Project-MONAI/MONAI)와 [내 fork](https://github.com/leecoring/MONAI)에 있습니다. 코드 인용의 출처와 라이선스는 [ATTRIBUTION.md](ATTRIBUTION.md)를 참고하세요.

<!-- docs:faq:7e6f5275 -->
## FAQ

Some frequent issues and their usual causes.

- The service does not start: check the configuration and the log output.
<!-- /docs:faq:7e6f5275 -->
