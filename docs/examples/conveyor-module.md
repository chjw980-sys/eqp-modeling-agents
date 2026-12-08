# 실습 예제 · Conveyor Transfer Module

가상의 교육용 조립체입니다. 수치와 조립 조건은 이 실습에서 제공하며, 사진·PDF·OneView 소스 없이 시작할 수 있습니다. 현재 프로젝트의 모델링 도구를 사용하거나 간단한 모델을 만들 수 있는 새 프로젝트에서 실행합니다.

## 요청 입력

```text
교육용 Conveyor Transfer Module을 만들어줘. 단위는 mm, X는 이송 방향, Y는 좌우, Z는 위쪽이야. 원점은 베이스 중심의 바닥으로 정해. 기존 프로젝트 축이 다르면 변환을 명세해.

Base Plate: 600 × 320 × 20, 바닥 z=0.
Support Block: 좌우 2개, 각각 520 × 40 × 80. 왼쪽 중심 y=-120, 오른쪽 중심 y=+120. 바닥 z=20.
Roller: 지름 40, 길이 200. 축은 Y 방향. 중심 x=-200, -100, 0, 100, 200, 중심 z=100. 끝면 y=±100은 좌우 Support Block 내측과 닿아야 해.
Guard: 오른쪽 Support Block 상면에 올려. 중심 y=120, 520 × 30 × 45, 바닥 z=100.
Motion: 시연에서 Roller 다섯 개는 Y축을 중심으로 같은 방향으로 회전해. 인접 부품은 고정해.

부품 ID는 base-plate, support-left, support-right, roller-01~05, guard-right로 만들어줘. 프로젝트 원본과 도구에서 지원하는 3D 파일을 남겨. 회전을 지원하는 뷰어가 있다면 회전, 정지와 초기화까지 확인해.
```

## 역할별 예상 결과

| 역할 | 예상 결과 |
| --- | --- |
| Orchestrator | 입력 명세로 조립과 검증 작업을 나누고 사용 도구 및 출력 형식을 기록 |
| Vision | 사진·PDF 근거가 필요한 변경이 들어오면 확인. 이 실습에서는 위 치수표를 입력 명세로 전달 |
| Design | Base Plate 한 개, Support Block 두 개, Roller 다섯 개, Guard 한 개와 좌표 및 장착 접점 정의 |
| Modeling | 위 ID를 가진 조립체와 내보낸 파일. 동작이 구현됐다면 Roller 축과 초기 자세가 맞아야 함 |
| Viewer | 작업 범위에 뷰어가 포함된 경우에만 개별 Roller 선택과 회전·정지·초기화 연결 |
| Review | 아래 접점과 치수, 상태를 모델과 산출물에서 확인 |

## 확인할 수치

- 부품 9개가 한 조립체에 속합니다.
- Base Plate 상면과 Support Block 바닥이 z=20에서 닿습니다.
- Roller 양 끝 y=±100과 Support Block 내측이 맞물립니다. 인접 Roller의 축 간격은 100 mm이며 표면 간 간격은 60 mm입니다.
- Guard의 바닥과 오른쪽 Support Block 상면은 z=100에서 닿습니다.
- 바닥에서 Guard 꼭대기까지 전체 높이는 145 mm입니다.
- 애니메이션이 있으면 모든 Roller가 제자리에서 Y축을 중심으로 회전합니다. 정지와 초기화 후 고정 부품의 위치는 그대로입니다.
