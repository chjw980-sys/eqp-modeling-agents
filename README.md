# Equipment 3D Modeling Agents

Equipment 3D OneView 작업에 사용한 역할을 팀원이 가져다 쓸 수 있도록 OpenCode용 Markdown으로 정리했습니다. 에이전트는 맡은 범위의 자료를 읽고, 필요한 작업을 수행한 뒤 수정 사항과 검증 결과를 돌려주는 AI 작업 담당자입니다. 이 저장소는 역할 정의와 공개 재현 문서를 제공합니다.

## OneView 작업에 기반한 에이전트

| 에이전트 | 입력과 결과 |
| --- | --- |
| [`cg6300-detail`](.opencode/agents/cg6300-detail.md) | CG6300 공개 근거를 받아 암·외관을 고치고, 부품 ID와 이송 테스트를 확인합니다. |
| [`semvision-modeling`](.opencode/agents/semvision-modeling.md) | SEMVision G6/G7 공개 자료를 비교해 외부 전장 랙과 연결부를 구현하고, 격리와 내부 보기를 검사합니다. |
| [`oneview-workspace-ui`](.opencode/agents/oneview-workspace-ui.md) | 설비 전환·부품 검색·격리 요청을 받아 뷰어를 수정하고, 데스크톱과 오프라인 실행을 확인합니다. |
| [`oneview-pdf-vision`](.opencode/agents/oneview-pdf-vision.md) | 공개 PDF의 사진을 쪽별로 비교해 보이는 특징과 가려진 부분을 관찰 표로 전달합니다. |

앞의 세 파일은 실제 Codex 작업 분담과 공개 구현을 바탕으로 재작성했습니다. PDF 역할은 CG6300 조사 과정에서 HT044 사진집 109–110쪽을 대조했던 사례를 독립 지침으로 구성했습니다. 당시 별도 Vision 에이전트 호출은 확인되지 않았습니다. [실제 작업 사례와 시작 프롬프트](docs/oneview/WORKFLOW.md) · [고정 커밋 빌드와 구현 비교](docs/oneview/REPRODUCE.md)

## 내려받아 적용하기

공개 OneView 소스를 대상으로 먼저 연습하려면 Windows PowerShell에서 아래 명령을 실행합니다. 첫 두 명령은 두 폴더가 없는 상위 디렉터리에서 실행합니다. 역할 파일에 있는 `src/`와 조사 문서 경로는 `eqp_modeling`을 기준으로 합니다.

```powershell
git clone https://github.com/chjw980-sys/eqp-modeling-agents.git
git clone -c core.autocrlf=false --branch feature/cg6300-oneview-mvp https://github.com/chjw980-sys/eqp_modeling.git
git -C ./eqp_modeling switch --detach 2ae3f5055c6cecbaf1ac46ca4f15e3f47df623cd
New-Item -ItemType Directory -Force -Path ./eqp_modeling/.opencode/agents | Out-Null
$roles = 'cg6300-detail', 'semvision-modeling', 'oneview-workspace-ui', 'oneview-pdf-vision'
foreach ($role in $roles) {
    $source = "./eqp-modeling-agents/.opencode/agents/$role.md"
    $destination = "./eqp_modeling/.opencode/agents/$role.md"
    if (Test-Path -LiteralPath $destination) { throw "Compare the existing agent first: $destination" }
    Copy-Item -LiteralPath $source -Destination $destination
}
Set-Location ./eqp_modeling
```

OpenCode에서 `eqp_modeling`을 열고 `@cg6300-detail`처럼 파일명을 입력합니다. 역할 문서의 **요청 예시**부터 실행하고 **완료 기준**으로 결과를 확인합니다. 기존 프로젝트에 적용할 때는 복사 대상 경로를 바꿉니다. 위임 기능이 없는 도구에서는 역할 파일의 본문을 순서대로 붙여넣을 수 있습니다. 사내 Codemate에서 등록·위임은 미검증입니다.

## 기존 V7 설계 역할

[Equipment 3D OneView V7 R9](https://github.com/chjw980-sys/eqp_modeling/blob/94eaf2331ca77d04ce38420252a35e57cb55b175/Equipment_3D_OneView_V7.md)의 범용 설계 역할은 다음 파일에서 사용할 수 있습니다.

- [Orchestrator](.opencode/agents/orchestrator.md): 전체 계획과 단계별 검증
- [Vision](.opencode/agents/vision.md): 사진·도면 근거 추출
- [Design](.opencode/agents/design.md): 부품 및 조립 명세
- [Modeling](.opencode/agents/modeling.md): 형상 구현 및 테스트
- [Review](.opencode/agents/review.md): 독립 검토

V7 흐름은 해당 정의를 대상 프로젝트에 복사한 뒤 `orchestrator`를 선택합니다. 위임을 지원하지 않는 환경에서는 Vision → Design → Modeling → Review 순서로 진행합니다. 도구와 모델 접근은 실행 환경의 권한을 따릅니다.
