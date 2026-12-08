# Equipment 3D Modeling Agents

[Equipment 3D OneView V7 R9](https://github.com/chjw980-sys/eqp_modeling/blob/94eaf2331ca77d04ce38420252a35e57cb55b175/Equipment_3D_OneView_V7.md) 정의를 OpenCode용 Markdown 설정 5개로 분리했습니다. 실제 작업 세션의 복제본은 아닙니다. 설비 모델, 회사 자료, 도면과 계정 설정은 포함하지 않습니다.

- [Orchestrator](.opencode/agents/orchestrator.md): 전체 계획과 단계별 검증
- [Vision](.opencode/agents/vision.md): 사진·도면 근거 추출
- [Design](.opencode/agents/design.md): 부품 및 조립 명세
- [Modeling](.opencode/agents/modeling.md): 형상 구현 및 테스트
- [Review](.opencode/agents/review.md): 독립 검토

## 적용 방법

대상 프로젝트의 `.opencode/agents/`에 필요한 파일을 복사하고 OpenCode를 다시 열어 `orchestrator`를 선택하세요. 위임 미지원 환경에서는 한 세션에서 Vision → Design → Modeling → Review 순으로 진행하세요. 동일한 이름의 파일은 복사 전에 비교하세요.

사내 Codemate에서 실행·위임은 아직 검증하지 않았습니다. 역할별 작업 범위는 프롬프트 지침이며 도구 권한 자체는 아닙니다. 모델 및 도구 접근은 대상 환경의 정책에 따라 별도로 설정하세요.
