# v0.18.35a — 샤우트몬 / 가무드라몬 라인 (11종)

## 배포 파일
- index.html (버전 dv-01835), patch.js, lang_en.js
- assets/digimon/<11개 id>/ (신규 도트)
- lang.js / sprite_data.js / retro_ui.js 는 기존 파일 그대로 (변경 없음)

## 변경 내용
- patch.js: G27 draw 래핑 직후에 신규 모듈 추가 (등록, 진화, 패시브, 디지크로스, E 스킬 6계열, 상태 정리). AUG의 augModeActive에 c.shmSpin||c.shmSeq 추가, SYN_FORMS_RAW 11종 추가.
- 래핑한 함수: v011Bonuses, calc, v5EvoOptions, baseStarterFor, skillInfo, v15FusionOptions, v15Fuse, skillE, startUltimate, ultimateName, moveSpeed, basicAttack, enemyUpdate, drawChar, evolve, initGame, update, draw
- lang_en.js: 이름 11종, 패시브명, E 설명 추가

## v0.18.35a 수정
1. 가무드라몬 계열 E: 자체 회전 연출 삭제, 회전 중 skill1 모션을 0.5초마다 좌우 교대 출력(시작 방향=현재 바라보는 방향), 충격파는 바라보는 방향으로 skill1(준비) → skill2
2. 샤우트몬/오메가/DX: 첫 음파를 부채꼴 판정에서 투사체(관통, 적당 1회 피해)로 변경
3. 도르빅크몬 지맥의 힘: 주변 적 위치에 생성. 적 2체 이상=항상 추적(이미 대상인 적 제외 우선), 1체=추적1→랜덤2 반복, 0체=랜덤
4. 샤우트몬 X4K/X7 검기 간격 .24→.44초 (X7 내려찍기도 그만큼 뒤로 밀림)

## 임시 수치 (기획안 미정, 조정 필요)
열정 +10%/20%/30% (10레벨당), 디지크로스 ATK +6/9/12%, 관성 +10~40%, 스핀/충격파/균열 수치, 지맥의 힘 반경·주기, 디지털 속성(백신/바이러스) 배정, 음파 투사체(속도 560 · 반경 r×0.30 · 사거리 r×1.6), 지맥 탐지 반경 360

## 미구현/보류
- Q 궁극기: 효과 없음("준비 중" 메시지, 게이지 소모 없음). 정보 수령 후 추가 패치.

## 미검증
실제 volcano 아트(테스트는 대체 이미지), 4층 적 용암구멍 재검증, 오디오, 모바일 조작, 다수 적 성능, 류다몬/코맨드라몬 홀드 E 회귀, 영문 문구
