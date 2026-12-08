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

## 사내 프로젝트에 적용하기

사내 Git에서 이미 내려받은 사본 또는 승인된 경로로 전달받아 압축을 푼 폴더를 준비합니다. 작업할 프로젝트 루트에서 PowerShell을 열어 아래 명령을 실행하고, 공유본의 로컬 폴더 경로를 입력합니다. 설치는 로컬 파일 복사로 진행됩니다. 복사 대상에 이름이 겹치면 변경하기 전에 중단합니다.

```powershell
$sharedRoot = Read-Host '공유본을 내려받거나 압축을 푼 로컬 폴더 경로'
if ([string]::IsNullOrWhiteSpace($sharedRoot) -or !(Test-Path -LiteralPath $sharedRoot -PathType Container)) {
    throw 'Select an existing folder containing the shared agent pack'
}
$roles = 'orchestrator', 'vision', 'design', 'modeling', 'viewer', 'review'
$agentDir = './.opencode/agents'
$sharedDir = Join-Path $sharedRoot '.opencode/agents'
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

사내에서 OpenCode 형식을 지원하는 환경이라면 대상 프로젝트를 열고 주 에이전트로 `orchestrator`를 선택합니다. 위임을 지원하지 않는 도구에서는 역할의 Markdown 본문을 작업 순서대로 적용합니다. 사내 Codemate에서의 등록과 위임은 미검증입니다. 업데이트는 사내 Git 또는 승인된 배포 경로에서 받은 최신 사본으로 기존 정의와 비교해 반영합니다.

## 복사해서 쓰는 요청

```text
대상 설비/구성: [설비명, 모델 또는 설치 구성]
작업 범위: [전체 설비 또는 모듈·부품과 요청 변경]
입력 자료: [사내에서 사용이 승인된 사진·도면·PDF의 로컬 또는 사내 공유 경로]
대상 프로젝트/도구: [현재 프로젝트와 사용하는 3D 도구]
산출물: [프로젝트 원본, STEP·GLB 등 내보내기 형식, 필요 시 뷰어]
완료 기준: [필요한 외형, 접점, 동작과 검증 방법]

기존 파일, 좌표계, 조립 계층과 빌드 절차를 확인해. 작업에 필요한 역할을 호출하고, 각 부품에서 확인된 내용과 추정한 내용을 기록해. 모델에서 연결부와 동작을 확인한 뒤 실행한 검사와 미확인 항목을 보고해.
```

예를 들어 신규 이송 모듈은 사진 근거 → 조립 명세 → 형상 → 검토를 진행합니다. 기존 장비의 트리에서 부품을 선택하는 기능은 뷰어와 검토 역할부터 적용할 수 있습니다.

- [합성 예제로 처음 연습하기](docs/examples/conveyor-module.md)

설비 자료는 승인된 로컬 폴더나 사내 공유 경로에서 읽습니다. 모델과 도구는 사내에서 승인된 설정을 사용하고, 결과물은 승인된 프로젝트 경로에 저장합니다.
