# Equipment 3D Modeling Agents

설비 모델링에 공통으로 필요한 조사, 조립 명세, 3D 구현, 뷰어 통합과 검증을 역할별로 맡깁니다. 대상 프로젝트의 CAD나 웹 3D 도구, 파일 형식, 좌표계와 모델을 사용합니다. 기존 모델의 일부를 수정하거나 사진과 도면에서 새 조립체를 만드는 작업에 적용할 수 있습니다.

## 범용 에이전트

| 역할 | 맡기는 일 | 산출물 |
| --- | --- | --- |
| [`orchestrator`](.opencode/agents/orchestrator.md) | 작업을 나누고 필요한 역할을 호출 | 범위, 검증 결과, 인계 |
| [`vision`](.opencode/agents/vision.md) | 사진·PDF·도면의 형상, 접점, 가림 분석 | 출처와 확인 수준을 포함한 관찰 표 |
| [`design`](.opencode/agents/design.md) | 좌표, 부품 계층, 장착, 동작 결정 | 조립 명세와 검사 조건 |
| [`modeling`](.opencode/agents/modeling.md) | 형상, 연결부, 필요한 동작 구현 | 모델·내보낸 파일·렌더 |
| [`viewer`](.opencode/agents/viewer.md) | 뷰어의 부품 선택과 표시, 애니메이션 연결 | 뷰어 변경과 실제 조작 결과 |
| [`review`](.opencode/agents/review.md) | 근거와 모델·산출물 대조 | 결함 목록과 재현 방법 |

## 자기 프로젝트에 적용하기

작업할 프로젝트 루트의 PowerShell에서 실행합니다. 복사 대상에 이름이 겹치면 변경하기 전에 중단합니다.

```powershell
git clone https://github.com/chjw980-sys/eqp-modeling-agents.git ../eqp-modeling-agents
$roles = 'orchestrator', 'vision', 'design', 'modeling', 'viewer', 'review'
$agentDir = './.opencode/agents'
$sharedDir = '../eqp-modeling-agents/.opencode/agents'
foreach ($role in $roles) {
    if (!(Test-Path -LiteralPath "$sharedDir/$role.md" -PathType Leaf)) {
        throw "Missing shared agent: $role"
    }
    if (Test-Path -LiteralPath "$agentDir/$role.md") {
        throw "Compare the existing agent first: $role"
    }
}
New-Item -ItemType Directory -Force -Path $agentDir | Out-Null
foreach ($role in $roles) {
    Copy-Item -LiteralPath "$sharedDir/$role.md" -Destination $agentDir
}
```

OpenCode에서 해당 프로젝트를 열고 주 에이전트로 `orchestrator`를 선택합니다. 기존 공유 저장소가 있으면 `git -C ../eqp-modeling-agents pull --ff-only`로 내려받고 설치 명령의 첫 줄을 생략합니다. 이미 등록한 역할은 기존 정의와 비교해 갱신합니다. 위임을 지원하지 않는 도구에서는 역할의 Markdown 본문을 작업 순서대로 적용합니다. 사내 Codemate에서의 등록·위임은 미검증입니다. [OpenCode 에이전트 문서](https://opencode.ai/docs/agents/)

이전 배포본에서 복사한 설비별 정의는 각 대상 프로젝트에 남아 있을 수 있습니다. 범용 역할만 목록에 표시하려면 해당 파일을 `.opencode/agents/` 밖으로 옮깁니다. 공유 저장소에서는 [실습 지침](docs/oneview/roles/)에서 찾을 수 있습니다.

## 복사해서 쓰는 요청

```text
대상 설비/구성: [설비명, 모델 또는 설치 구성]
작업 범위: [전체 설비 또는 모듈·부품과 요청 변경]
입력 자료: [승인된 사진·도면·PDF 경로 또는 공개 링크]
대상 프로젝트/도구: [현재 프로젝트와 사용하는 3D 도구]
산출물: [프로젝트 원본, STEP·GLB 등 내보내기 형식, 필요 시 뷰어]
완료 기준: [필요한 외형, 접점, 동작과 검증 방법]

기존 파일, 좌표계, 조립 계층과 빌드 절차를 확인해. 작업에 필요한 역할을 호출하고, 각 부품에서 확인된 내용과 추정한 내용을 기록해. 모델에서 연결부와 동작을 확인한 뒤 실행한 검사와 미확인 항목을 보고해.
```

예를 들어 신규 이송 모듈은 사진 근거 → 조립 명세 → 형상 → 검토를 진행합니다. 기존 장비의 트리에서 부품을 선택하는 기능은 뷰어와 검토 역할부터 적용할 수 있습니다.

- [합성 예제로 처음 연습하기](docs/examples/conveyor-module.md)
- [실제 OneView 작업 사례](docs/oneview/WORKFLOW.md)
- [공개 OneView 빌드 및 변경 전후 재현](docs/oneview/REPRODUCE.md)

팀 저장소에는 공유 가능한 역할 정의와 문서를 올립니다. 조직 자료와 프로젝트 산출물은 각 팀의 승인된 환경과 저장 위치를 따릅니다.
