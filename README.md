# anime-3d-match

**원화에서 좋아했던 표정을 3D에서도 지키는 캐릭터 제작·검수 스킬**

A Codex skill for matching 3D characters to concept art. Compare a reference, a baseline and a revision from the same viewpoint, then test one change at a time. Instructions and examples are in Korean.

정면은 닮았는데 옆얼굴이 어색할 때, 어디부터 고쳐야 할까요? 이 스킬은 원화와 모델을 같은 시점에 놓고 카메라, 형상, 가림, 음영을 차례로 살핍니다. 예를 들어 눈이 졸려 보이면 윗속눈썹 아래의 그림자만 꺼 봅니다. 시선이 돌아온다면 눈 크기를 유지한 채 그림자 면부터 조정합니다.

[제작 지침](skills/anime-3d-match/SKILL.md) · [증상별 교정 사례 7가지](skills/anime-3d-match/references/examples.md) · [작업 기록 양식](skills/anime-3d-match/assets/handoff.md)

## 설치

Codex에서 아래 문장을 그대로 사용하세요.

```text
$skill-installer https://github.com/YoungJun-Sim/anime-3d-match/tree/main/skills/anime-3d-match 에 있는 스킬을 개인용으로 설치해 줘. 같은 이름의 스킬이 있으면 먼저 차이를 확인해 줘.
```

직접 설치하려면 **Code → Download ZIP**으로 받은 파일의 압축을 풀고 `skills/anime-3d-match` 폴더 전체를 개인 스킬 폴더에 복사합니다. `CODEX_HOME`을 따로 지정한 경우 그 아래의 `skills`를 사용하세요.

| 환경 | 설치 후 확인할 파일 |
| --- | --- |
| Windows | `%USERPROFILE%\.codex\skills\anime-3d-match\SKILL.md` |
| macOS · Linux | `~/.codex/skills/anime-3d-match/SKILL.md` |

설치 후 Codex를 다시 시작하고 새 대화에서 `$anime-3d-match`를 호출하세요. 이 저장소에는 텍스트 지침과 양식만 들어 있습니다. 실제 조형과 렌더링에는 본인의 원화나 기준 모델, Blender 등 작업 도구가 필요합니다.

## 첫 작업

정면과 측면 원화, 현재 모델, 마음에 든 이전 버전 중 준비된 자료를 지정하세요. 보존할 부분과 이번에 멈출 지점을 함께 알려 주면 비교가 쉬워집니다.

```text
$anime-3d-match 정면 눈매와 입은 그대로 두고 측면의 이마가 답답해 보이는 원인을 찾아 줘.
머리카락을 숨긴 두상과 앞머리를 켠 모습을 같은 카메라에서 원화에 겹쳐 보여 줘.
원화에서 직접 읽은 선과 추정한 선을 구분하고, 이번엔 진단까지만 해 줘.
```

| 단계 | 판단에 쓰는 화면 | 확인할 질문 |
| --- | --- | --- |
| 시점 맞추기 | 원화와 기준본의 반투명 겹침 | 눈·코·귀가 같은 방향으로 밀리는가? |
| 형상 분리 | 단색 윤곽, 흰 모델, 제어망 | 머리카락을 숨겨도 이마와 턱의 차이가 남는가? |
| 부분 수정 | 원화·기준본·후보의 같은 크기 비교 | 측면을 고친 뒤 정면과 반측면의 인상도 유지되는가? |
| 동작과 내보내기 | 같은 시각의 작업 파일과 실제 뷰어 | 옷과 피부가 닿는가, 가로지르는가? 어느 쪽에서 보이는가? |

원화가 없으면 승인된 화면을 기준으로 삼고, 처음부터 만드는 경우 설명을 바탕으로 첫 시안을 정합니다. 검증한 범위와 아직 확인하지 못한 범위를 구분합니다.

## 다른 작업 예시

```text
$anime-3d-match 기준본의 복사본에서 한쪽 옆머리만 시험해 줘.
흰 모델에서도 끈처럼 보이는지 확인하고, 한 다발의 폭과 끝을 먼저 다듬어 줘.
정면과 양쪽 사선에서 기존 인상이 유지되는지 비교해 줘.
```

```text
$anime-3d-match 팔을 올릴 때 소매가 피부를 통과하는 구간을 찾아 줘.
원본 동작은 유지하고 Blender와 내보낸 GLB를 동일한 시각에 비교해 줘.
표본 검사와 전체 검사를 구분하고 겹친 프레임은 한 번씩만 세어 줘.
```

## 매번 기본으로 쓰려면

원하는 프로젝트의 `AGENTS.md`에 아래 규칙을 추가하세요. 모든 프로젝트에 적용하려면 개인 전역 지침 파일에 추가하세요.

```text
3D 캐릭터를 제작·수정·검수할 때 $anime-3d-match를 먼저 읽고 해당 단계에 적용한다.
사용자가 승인한 특징과 작업 범위를 지키고, 같은 시점에서 한 가지씩 비교한다.
```
