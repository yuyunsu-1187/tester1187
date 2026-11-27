# 인계 맥락 — 웹 세션에서 조사한 사실과 맥미니에서 확인할 것

> 목적: 맥미니 세션이 이 프로젝트의 배경 사실을 같은 수준으로 알고 이어가도록 하는 문서.
> 배경: 2026-11-27 웹 세션이 Google Drive(옵시디언 볼트·6월 QA 보고서·10/21 보관 안내)를 조사한 결과. 로컬 파일은 보지 못했다.
> 관련: PROJECT.md · OPEN_QUESTIONS.md
> 상태: 사실 구분 — [Drive 확인] 문서에서 직접 읽음 / [추정] 근거만 있음 / [미확인] 모름

## 6월 파이프라인 (Drive의 QA 보고서·매니페스트 기준)

- [Drive 확인] 흐름: 대본(타임코드 구간, 자막 청크) → 음성 → 웹툰풍 정지컷 → ffmpeg 합성 → QA(json + md).
- [Drive 확인] 음성: ElevenLabs eleven_multilingual_v2, stability 0.60, similarity 0.80, style 0.08, speaker boost off, 낮은 피치·속삭임 태그 없음. 글자 단위 정렬 파일을 자막 타이밍에 사용. 음성 ID는 6월 QA json 참고.
- [Drive 확인] 영상: 1920x1080, 약 10Mbps, AAC. 장면 9~12개, 컷 74~77개, 컷 최대 8초, 자막 최대 22자.
- [Drive 확인] QA 항목: 음성·영상 오차, 최대 컷 길이, 자막 청크 수, 검은 화면 검사, 훅·이탈 위험 점수, 안전 항목.
- [Drive 확인] 6/21 「환자는 없었다」: 처음엔 ffmpeg 빌드에 subtitles 필터가 없어 SRT를 분리했고, V2에서 장면 패널 모션코믹 + 자막 굽기로 바꿨다. 장면 폴더 구조는 scene_XX/{image,audio,dialogue,subtitle,meta,clip}.
- [Drive 확인] 6/13 최종 4편(부산 공동현관, 가스검침원 사칭 × 목소리 A/C): A/C 비교 결과 파일은 못 찾았다.
- [Drive 확인] 6월 사람 피드백: 너무 정적, 너무 어두움, 자막 싱크 불일치. 대본 수정은 사실관계 정정(고립된 골목 → 보도된 밝은 번화가)이 주였고, 재미에 대한 불만은 읽은 기록에서 못 찾았다.

## 업로드·보관·중지 상태

- [Drive 확인] 업로드: UPLOAD_MANIFEST.json이 영상·썸네일·SRT·script.md·QA를 Drive 폴더 MacMaster_Uploads/horror_animation_longform/<프로젝트>/ 로 복사한 목록. YouTube API 자동 업로드 흔적은 못 찾았다.
- [Drive 확인] 10/21 보관: 프로젝트 전체와 ~/dev-worktrees/horror-phase2(브랜치 codex/phase2-hard-gate-validator, 변경 0, 커밋은 ~/dev/.git에 남음)를 암호화해 Drive MacMaster_Project_Archive/2026-10-21/horror-animation/ 에 14조각으로 올렸다. 공유 Git에 커밋 안 한 .planning 수정도 보관본에 있다.
- [Drive 확인] 매일 09:00 소재 수집 launchd(com.yunsu.horror-source-collector)는 bootout 상태이고 plist는 보관본 launchd/ 에 있다.
- [Drive 확인] 복원 방법은 같은 Drive 폴더 계열의 RESTORE.md. 복호화 키 파일은 맥미니에 있고 업로드 금지. 키 내용·경로를 이 저장소나 대화에 쓰지 말 것.
- [미확인] 로컬 원본(~/dev/10_sub_agents_v2/horror_animation_longform)이 아직 남아 있는지, 지워졌는지.

## 관련 에이전트·규칙

- [Drive 확인] 8/28 커밋 기록에 scenario_shorts_agent, salkka_lab_shorts, tts_agent가 있다. salkka_lab_shorts는 10/14 암호화 백업이 있다. 내용은 못 읽었다.
- [Drive 확인] 옵시디언 projects_overview(8/28)에는 이 프로젝트가 없다. 전용 노트도 없어서 나중에 노트를 작성할 것.
- [Drive 확인] 8/28 기준 작업 규칙: 코딩은 Codex, Claude Code는 설계·판단·오케스트레이션. Python 에이전트는 독립 venv. MD 문서 80줄 가드. 커밋 전 시크릿 스캔, .env 커밋 금지.
- [추정] 위 규칙이 지금도 유효한지는 ~/dev/CLAUDE.md 등으로 확인 필요.

## 맥미니에서 확인할 것 (읽기 전용)

1. 로컬 원본 폴더 존재 여부, projects/ 아래 6월 프로젝트 폴더 목록.
2. 6월 대본 샘플 3편(script.md 등)의 위치와 분량.
3. 이미지 생성 경로: 6월에 이미지를 어떻게 만들었는지(코드·설정), ChatGPT 구독/Codex CLI 사용 가능 여부.
4. 채점용 모델 호출 가능 여부: codex CLI 설치·로그인·비대화식 호출.
5. launchd 수집기 상태(bootout 확인), 소재 수집 스크립트의 수집 출처 목록.
6. ~/dev/CLAUDE.md 등 현재 작업 규칙 문서와 이 문서의 규칙 비교.
7. 6/13 A/C 비교 결과와 phase2 hard-gate 설계 문서(.planning)가 있는지.
