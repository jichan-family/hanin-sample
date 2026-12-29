# 새 대화에서 이어가기 (Claude용 메모)

## ★ 지금 상태 (먼저 읽기 — 2026-12-08 갱신)
- 앱 최신 버전: **v0.7.0** (배포·적용 완료). 버전별 내용은 아래 '## v0.x.x' 절과 설계 문서 '수정 이력'.
- **할 일의 기준은 설계 문서 '수정 대기' 목록 하나뿐.** 이 파일 아래쪽 옛 절(v0.5.x 등)에 적힌 '나중에 할 것'·'등록 대기'는 지난 기록이라 다시 하지 않는다. 끝낸 일은 수정 대기에서 지우고 수정 이력으로 옮긴다.
- 끝난 일(다시 하지 말 것): 제이와이트리켐 출고 샘플 7건 등록(12-08, 제이와이트리켐-98~103·-90 출고 3건), 한인-220 용도 수정, DW-SAM-18-1·18-2·22 등록(한인-224~226), 샘플 용도 '~ 연구개발용' 일괄 정리·오타 수정(12-07).
- 앱 데이터 읽기·쓰기는 **내장 브라우저 + 화면 통로(callback)** 로 한다. CLAUDE_CODE(아래 'Claude 입력 통로')는 필요 없음:
  내장 브라우저로 앱 주소를 연 뒤 javascript_tool에서
  `fetch(base+'/callback?nocache_id='+Date.now(), {method:'POST', headers:{'Content-Type':'application/x-www-form-urlencoded;charset=utf-8','X-Same-Domain':'1'}, body:'request='+encodeURIComponent(JSON.stringify([함수명, JSON.stringify(인자배열), null,[0],null,null,1,0]))})`
  (base = 앱 주소에서 /exec 뺀 것). 응답은 `)]}'` 떼고 JSON.parse → [0][1][1]을 다시 JSON.parse. 쓰는 함수: getAll(pw), saveRow(pw, 표, 행), saveShipment(행), runBatchUi(pw, ops, apply), checkUpdate(pw), applyUpdate(pw), keLookup([CAS]), casCheck({cas,smiles}). 편집 비밀번호는 사용자에게 받는다.
- 저장은 수정일 검사가 있음(v0.6.9): getAll로 받은 최신 행을 고쳐서 보낼 것(오래된 행이면 STALE 오류).

## 일하는 규칙 (사용자 요청)
- **수정안은 누적이 기본.** 버그 제보든 수정 요청이든 바로 코드를 고치지 말고 설계서 "수정 대기"에만 쌓는다. 사용자가 "적용"(수정 진행)이라고 할 때만 코드 수정·배포.
- 큰 화면 변경은 적용 때 시험 화면(mock) 스크린샷으로 보여 준다.

- 이 저장소가 기준 코드. releases/<버전>/ = Apps Script에 들어가는 파일, latest.json = 앱이 읽는 최신 버전.
- src/ = 화면 코드 원본(app.js, editor.js, docs.js). src/mk.sh가 Editor/Docs/App.html을 만듦.
- Code.gs, Index.html은 releases/<최신>/ 것을 그대로 고쳐 씀.
- Templates.gs(직인 포함)는 저장소에 없음. 사용자 Apps Script에만 있음. 서류 양식은 Forms.gs(저장소, 업데이트로 교체)가 Templates보다 우선. 양식 만들기: tools/mk_rnd2.py, mk_cas3.py.
- 새 버전 배포: 파일 고침 → releases/<새버전>/ 에 넣고 latest.json 갱신 → push → 사용자가 앱 [설정 → 업데이트] 클릭.
- tools/build.cjs + t1.py/t2.py = 로컬 시험 화면(mock) 만들기·검사. src/mk.sh = v6 js → html + 시험 화면 빌드(라이브러리는 npm에서 받아 web6에 둠: openchemlib, exceljs, jszip, @rdkit/rdkit).
- 구조 좌표: Claude가 SMILES로 등록할 때는 tools/claude_ops.js가 RDKit(CoordGen)으로 배치를 잡음(npm i @rdkit/rdkit, RDKIT_JS로 경로). 앱 안에서는 편집기 [구조 정리], 설정 → 기타 → [모든 구조 정리].
- 직인: 원본 그대로 저장(흰 배경만 투명). 출고사 '직인' 칸은 길면 직인2~10 칸에 나눠 저장(Code.gs LONG_COLS). 확인서 직인 위치는 tools/fix_stamp.py(오른쪽 탭 + 단·문단 기준 고정 — Google PDF 변환이 글자 기준 위치를 모름).
- 설계 문서(수정 이력·수정 대기): https://claude.ai/artifact/NaHJvKMCxWmb93kNr5ftZt
- 앱 주소: https://script.google.com/macros/s/AKfycbx-H45kAzQLNA_t7ZCSGLUJ_UlTk5nB1b2k0f80HQZ12N2kNPj4VEmkdZoum_EYA2k/exec
- 편집 비밀번호는 사용자가 직접 입력. 보안은 신경 쓰지 않아도 됨(회사 방침).

## Claude 입력 통로 (v0.5.3~)
- 앱 주소로 POST: {code, action:'preview'|'apply', ops:[...]}. code = 스크립트 속성 CLAUDE_CODE(사용자가 설정 → 여러 개 등록에서 정함, 대화에서 받음).
- ops: addSample{data} · updateSample{관리번호, data} · addShipment{관리번호, data}. 구조는 tools/claude_ops.js로 계산(smiles → idcode 등).
- v0.5.7~: 같은 묶음 안의 addShipment가 방금 addSample한 관리번호를 찾음(미리보기에서도) → 등록+출고를 한 번에. 용도는 서버에서 '~ 연구개발용'으로 맞춤, 출고 가격은 만원 단위 숫자(300)로 맞춤.
- 용도 규칙: 사용자가 용도를 알려주면 항상 '~ 연구개발용'으로 저장(신고면제 '구체적 용도에 대한 설명').
- 보내는 법: 내장 브라우저에 앱을 연 뒤 javascript_tool로
  `await (await fetch(location.href.split('?')[0], {method:'POST', body: JSON.stringify(req)})).json()`
  (본문은 문자열 → text/plain, preflight 없음). 먼저 preview로 사용자에게 보여주고 apply.
- 기록: 시트 '입력기록'.

## MSDS (v0.5.6~)
- 성분 표(행: 물질명·CAS·함량·면제번호, '나머지' 가능) = MSDS 작성 화면·혼합물 샘플('성분' 칸 JSON) 공용(app.js ctInit/ctResolved).
- 유해성 자료: docs.js SOLV(용매) + BASE_COMPS(기본값) + 시트 '성분사전'(설정 → 성분 사전, 우선). 혼합물 분류 규칙은 docs.js classify.
- 조성 붙여넣기: "HI-SW-01 AgNO3 1.7%, LiCl 2.12% in DMSO" 줄마다 제품 하나. 여러 줄이면 한 번에 Excel.
- 작성 이력: 시트 'MSDS이력' 입력 JSON(성분 포함) → 화면에서 검색·불러오기. [샘플로 저장] = 혼합물 샘플 생성.
- 15번 규제 중 산안법·화관법은 기본값이 '확인 필요' — 사용자 확인 후 사전에서 고침.
- v0.5.7 MSDS 엑셀: 출고사 'MSDS양식'에 따라 docs.js buildMsdsHanin(ExcelJS, 기존 회사 양식 비슷하게·내용은 E열 한 칸·병합은 머리말 상자·구성성분 표만) / buildMsdsLs(받은 엘에스켐 파일을 틀로 JSZip+DOMParser로 칸 값만 바꿈, 성분 3개 이상이면 33행 복사해 아래를 밀어냄, 그림문자는 B20에 새로 그림). 틀·로고는 Forms.gs FORMS.msdsLs·logoHanin(tools/mk_msds_tpl.py로 만듦).
- 엘에스켐 1번 권고 용도는 앱 값(기본 '연구개발용')을 씀 — 원본의 '감압점착제…'를 쓸지는 사용자에게 아직 확인 안 함.

## 화면 공통 (v0.5.7~)
- 저장·삭제 버튼은 app.js busy()로 감쌈('저장 중…', 끝나면 창 닫고 toast '저장됨', 오류면 창 유지). 새 저장 함수도 같은 방식으로.
- v0.5.8: 목록 [엑셀로 받기](app.js exportList, 지금 걸러진 S.list), 조회 모드에서는 거래처 메뉴 숨김(대표님 조회용 — 서류 만드는 기능이 보이지 않게).
- 창 닫기는 글자 [닫기](.sh .x) + Esc. 넓은 곳 표시는 coFull('한인' → '한인정밀화학'), 저장 값은 '한인'.
- 신고면제: [+ 신청 기록]은 신청 칸만, 통지는 기록 줄의 [통지서 넣기](exNoticeFor) → 확인 후 저장하면 통지 완료. 줄마다 [삭제].
- 단량체 사전 [CAS로 구조 채우기] = 서버 pubchemByCas(CAS → SMILES) → RDKit 정리 → 미리보기 후 저장.
- 시험: /home/claude/t7.py(화면), nt/t.cjs(MSDS 엑셀을 node에서 만들어 LibreOffice로 PDF 확인).

## v0.5.9 (2026-12-01)
- 성분 표(app.js ct*): 행 번호·색 점(ctCol) = 비율 막대 색, 부족분 빗금 + [n번을 나머지로 채우기](ctFillRest). 자동으로 채운 CAS/면제번호는 c.autoCas/c.autoEx로 표시 → 물질명 바꾸면 ctMatch가 다시 찾음(못 찾으면 CAS 비우고 c.warn), 직접 넣은 CAS는 경고만. 면제번호는 sampleExFor(이름·제품명·CAS가 같은 샘플의 유효 면제번호).
- 기존화학물질 조회: 서버 keLookup(CAS 목록) → 한국환경공단 API(apis.data.go.kr/B552584/kecoapi/ncissbstn/chemSbstnList, searchGubun=2), 6시간 캐시. 키는 스크립트 속성 DATA_GO_KR_KEY(설정 → 기타 → 공공데이터 인증키, 사용자가 넣음 — 저장소·문서에 적지 말 것). 표시는 참고용(기존 KE-… / 목록에 없음).
- 한인 MSDS: 항목 값 E:G 병합, 항목 이름은 띄어쓰기에서 줄 나눔(wrapLabel), 폭 LBL_W 26 · VAL_W 74(LibreOffice로 맞춤). 로고는 Forms.gs logoHanin(825×135) + 상자 가운데 계산.
- 샘플 'MSDS번호' 칸(공단 제출 번호) → MSDS 머리말 '관리번호'(msdsMeta). 예전엔 샘플 관리번호가 들어갔음.
- 데이터 읽기(진단용): 내장 브라우저 앱 탭에서 `fetch(base+'/callback?nocache_id=1',{method:'POST',headers:{'Content-Type':'application/x-www-form-urlencoded;charset=utf-8','X-Same-Domain':'1'},body:'request='+encodeURIComponent(JSON.stringify(['getAll','[]',null,[0],null,null,1,0]))})` (base = exec 앞 주소). 같은 방식으로 runBatchUi(pw, ops, apply)도 부를 수 있음.
- 2026-12-01: 한인 샘플 78개 구조를 물질명(OPSIN)·직접 작성으로 넣음. 남은 35개는 고분자·이름 없음·금속 착물.

## v0.6.0 (2026-12-01)
- 샘플 등록·수정(#form)은 모달 DOM 그대로, CSS로 왼쪽 메뉴 옆 전체 화면(위 [← 돌아가기], 아래 고정 저장 막대).
- MSDS 작성 정보: 샘플 칸 'MSDS정보' JSON {"양식|형태": {최초, 개정, 최종, 개정기록[{일,내용}], 입력{성분…}, 저장일}}. 샘플에 없는 제품만 'MSDS이력'(제품명·양식·형태당 한 줄, 덮어씀). msdsTarget(same/match/copy/new), msdsMeta, msdsRecord(받을 때·저장할 때), msdsSave, msdsRevise(S.msdsRev).
- 개정은 [개정판으로 만들기]로만. 16번은 횟수·날짜만. 제품명 바꿔 저장 = 원래 샘플 복사해 새 샘플(신고면제·출고·MSDS번호 제외).
- 성분 표: keExisting(cas)면 배지 '기존물질', 면제번호 칸 잠금(ctExLock). 못 찾으면 '신규물질'.

## v0.6.4 (2026-12-01)
- 15번 화관법·화평법 자동 채움: 서버 keLookup(한국환경공단 chemSbstnList, 캐시키 'ke2:')이 typeList를 cls[{n,cont,excp}]로 돌려줌.
  docs.js setKe/keLaw — 화관법 = 인체등유해성물질(세분류 포함)·사고대비물질·허가·제한·금지·유독 목록 + (contInfo), 없으면 '해당없음'.
  화평법 = KE번호/기존화학물질이면 '기존화학물질', 아니면 '신규화학물질(기존화학물질 목록 미등재)'. 면제번호가 있으면 면제가 우선.
  성분 사전의 확정값(확인 필요 아님)이 KE보다 우선. 용매 기본값(해당없음)보다는 KE가 우선.
- app.js keEnsure: MSDS 받기 전에 모든 CAS 성분 조회 완료를 기다림. 미리보기는 S.keCache로 갱신.
- 산안법 자동 조회는 아직 없음: 공공데이터포털 '한국산업안전보건공단_물질안전보건자료 조회 서비스'(15157612) 활용신청 후 구현 예정. 인증키는 저장소에 두지 않음(설정 화면 → 스크립트 속성 DATA_GO_KR_KEY).

## v0.6.5 (2026-12-01)
- 15번 산안법 자동 채움: Code.gs koshaSa_(안전보건공단 MSDS 오픈API, 같은 DATA_GO_KR_KEY) — chemlist?searchCnd=1(CAS)&searchWrd → chemId → chemdetail15의 msdsItemCode O02(산업안전보건법에 의한 규제) itemDetail('|' 구분)을 ', '로. keLookup 결과에 sa로 붙임(캐시키 'ke3:'). KOSHA에 없는 CAS는 '' → '확인 필요'.
- docs.js keLaw(cas,'산안법') = r.sa. 우선순위: 성분 사전 확정값 → 공단 조회 → 용매 기본값 → '확인 필요'.

## v0.6.6 (2026-12-07)
- 파일명: 고객사 서류는 docFile(제품명, 서류명) = '제품명_서류명' (MSDS·자진확인서·CAS미부여확인서·단량체정보·물질식별정보). 연구개발용 확인서는 그대로.
- MSDS 작성: 작성 이력 → 상단 탭(setMsdsTab, #m_pane_write/#m_pane_hist). 성분표 아래 '+ 성분 추가' / '자주 쓰는 용매'(.schip) / '조성 한 번에 입력'(#<id>_pq, pasteGo; 한 줄이면 바로 표, 여러 줄이면 #<id>_pres에 제품별 목록). 팝업 pasteBox는 남아 있으나 쓰지 않음.
- 조성 입력 매칭 compLookup: 성분 사전 → 샘플 목록(sampleExFor) → CAS 번호. 못 찾으면 unknown → 표에서 [신규물질로 쓰기](ctNewOk).
- 자료 칸: '자료 없음 +' / '자료 있음' 배지가 버튼(dictOpen). 15번 버튼 '○○ 법적 규제 입력'. short(): 긴 이름은 syn → (단일 성분이면) 제품명 → 앞 37자…('용질' 없앰).
- 15번: 서버 keLookup에 saNf(안전보건공단 자료 없음, 캐시키 'ke4:'). docs keLaw(cas,k,name): KE·분류 없음 + saNf면 산안법 '해당없음', 단 hasMetal(name)이면 ''(확인 필요). 화관법도 KE 없음+금속이면 ''.
- 2번: 자료 없는 성분 때문에 분류가 없으면(out.noData) '분류되지 않음/MSDS 대상 아님' 문장 대신 분류·신호어·그림문자·P문구 '자료없음'. unclassified = 분류 없음 && 모든 성분 자료 있음.
- 미리보기: '받기 전에 채울 것'(.needl) — 제품명·성분·합계·못 찾은 성분·출고사 회사명/주소/전화·만료 면제번호. 자료없음 경고.
- 성상 나누기 splitLook(COLOR_RE): 샘플 성상 '흰색 파우더' → MSDS 성상 '파우더', 색상 '흰색'.
- CAS 확인: 서버 casCheck({cas,smiles}) (PubChem 분자식·구조 CAS 목록, 캐시 'cc1:'). 샘플 폼 #f_casChk: CAS 형식/검증숫자/확인됨/구조 다름/미확인.
- 면제 기간: exWarnFor(성분) — 만료면 MSDS 받기 확인·미리보기 빨강, 60일 안이면 경고. 출고 저장(만료만 있고 유효·대기 없음)·자진확인서도 확인 창.
- 데이터(12-07): 샘플 용도 96건 끝에 ' 연구개발용' 붙임, 오타 27건 수정. 용도 칸에 성상·날짜 등이 든 10건(한인-40~43, 케미웍스-4·5·7, 한인-168·169, 제이와이트리켐-73)은 그대로.

## v0.6.7 (2026-12-07) 출고 기록이 성분의 기준
- 출고.제출형태 JSON: {t:'neat'} 단일물질 | {t:'mix', c:[성분(ctRaw, 주성분 main:true)]}. 예전 {t:'sol',p,s}는 formComps가 읽을 때 성분으로 바꿈(서버 스키마 변경 없음). 함량 = 주성분 %.
- app: mainComp(s,inst)·formComps(f,s,inst)·formOfComps(L)·shipForm(x,s)·formLabel. 출고 기록 창 '출고 형태'(s_형태) + 성분표 s_comp. 출고 목록에 성분 배지·[서류](shipDocs).
- [제출 서류] 탭: '출고 기록' 선택(sd_ship, 기본 최근) → 그 출고의 출고사·고객사·성분. 성분표 sd_comp. 성분을 바꾸고 MSDS/자진확인서를 만들면 그 출고 기록에도 저장(sdSyncShip). 기록하기는 고른 출고에 제출일을, '새 출고'면 새 기록.
- MSDS: msdsFromSample(s, ship, link) 성분 = 출고 성분(mix면 저장된 MSDS 성분보다 우선). msdsCtx.shipId가 있으면 msdsRecord 끝에서 바뀐 성분을 출고 기록에 저장(사용자 결정 '가').
- 자진확인서: Docs.selfParts(comps, 수량) → 신규(면제번호 있거나 기존 아님)·기존(KE/기존화학물질/용매)·③(환경공단 cls·사전 화관법 → 인체급성/만성/생태/사고대비/제한·금지/허가). Docs.buildSelfCheck(v, stamp, parts)가 fillDocx pre 훅에서 selfTables로 표 줄 채움·추가(신규 최소 3줄, 기존 최소 2줄), 있음/없음 ■□만 바꿈. 양식 문구는 그대로.

## v0.6.8 (2026-12-07)
- 버그: 샘플 MSDS정보에 성분 없이 날짜만 있는 기록이면 성분이 비던 문제 — 저장 성분이 비면 출고·샘플 성분, 저장 색상이 비면 성상에서 나눈 색상.
- 성분 이름에 샘플 제품명(제품 코드)을 넣으면 substName(통지물질명 → 샘플 물질명)으로 바꿔 넣음(ctMatch·compLookup).
- 미리보기 경고: MSDS 최초작성일이 성분 면제번호의 통지일보다 앞서면.
- 16번 출처: 용매 문구는 액체 성분이 있을 때만, 공단 조회를 썼으면 "법적 규제 정보: 한국환경공단·안전보건공단" 줄.
- 데이터: 한인-220 DPNF-MOBA MSDS정보 최초 2026-11-27 → 2026-12-04(통지일, 사용자 결정), 저장 성분 이름 DPNF-MOBA → 통지물질명.

## v0.6.9 (2026-12-07)
- 자진확인서: ①② Word 자동 번호를 글자로(들여쓰기 left 800/hanging 400 유지) — PDF·다른 보기에서 1,2로 보이던 것. 표 줄 cantSplit. 신규물질 이름 다음 줄에 (면제번호).
- 저장 충돌 방지: 서버 staleCheck_(saveRow·saveShipment_) — 화면이 가진 수정일 ≠ 지금 수정일이면 STALE 오류(새로고침 안내). appVersion() + 화면 복귀 시 버전이 바뀌었으면 새로고침 알림(verBar).
- 데이터: 한인-220 MSDS정보를 다시 최초 2026-12-04·IUPAC명으로(예전 화면이 13:03에 덮어씀).

## v0.7.0 (2026-12-07)
- isSampleComp/markMain: 주성분 표시 없는 성분도 샘플 물질명·제품명·통지물질명·CAS로 주성분 판단. formOfComps(L, s)·shipForm: 성분 1개 100%가 샘플 물질이면 단일물질(저장된 예전 mix도 읽을 때 단일물질). 저장된 MSDS 성분에도 주성분 표시.
- 출고 목록: 날짜·고객사 줄바꿈 없음, 성분 배지 최대 300px 말줄임.
- MSDS 작성: 샘플로 돌아가기 버튼을 아래 버튼줄 오른쪽 끝으로(#m_from).

## v0.7.1 (2026-12-17) 삼성디스플레이 서류
- src/app.js·docs.js를 이번에 releases 최신과 맞춤(이전엔 src가 v0.5.x로 뒤처져 있었음). 앞으로 고칠 때는 releases/<최신>/App.html·Docs.html 본문 = src와 같은지 먼저 확인.
- SUB_DOCS에 '화학물질보증서'·'경고표지'. coDocs: 작성서류에 MSDS가 있는 출고사는 두 서류도 가능. [제출 서류] 탭 sdcRun·labelRun(sdReadyComps 공통).
- 보증서 docs.js buildSdcGuarantee(v, comps, stampB64): SDC Rev6.0 엑셀 칸만 바꿈. 신규물질(면제 또는 기존 아님) → J15 등록면제대상 ■, 기존만 → L14 없음 ■. 화관법 sdcHaz(KE cls), 산안법 sdcSa(공단 sa→사전→용매 LAW_SOLV), CMR은 사전 cls carc/repr, 위험물은 MSDS s15. 배출량·잔류성·물환경·대기·SDC등급은 '없음'+확인 목록. 2번 표 6개까지(이름 칸 G60 서식 복사+줄바꿈, 함량은 G61 % 서식).
- 보증서 양식은 저장소에 없음(SAMSUNG SECRET + 직인): 설정 → 기타 → 고객사 양식에서 사용자가 올림 → Code.gs saveFormFile(드라이브 파일, 스크립트 속성 FORM_sdcGuar) → getTemplates가 T.sdcGuar로 넣음. 공개 저장소에 대외비·직인 파일을 넣지 말 것.
- 경고표지 buildLabel: ExcelJS, B2:D6 = 90×60 mm, 그림문자 T.ghs, 로고 T.logoHanin(한인일 때). P문구 170자 넘으면 'MSDS 참조'. PDF는 deliver(...,{actual:true}) → toPdf opt.actual = fitw=false&scale=1(실제 크기).
- 시험: /home/claude/nt/t.cjs(@xmldom/xmldom·jszip·exceljs로 docs.js를 node에서 실행, tpl.json에 양식) → soffice로 PDF.

## 데이터 넣는 경로 (중요)
- 접속코드(CLAUDE_CODE)는 사용자가 따로 정한 값이라 모를 수 있음. 편집 비밀번호로 runBatchUi를 부르는 게 확실함: 내장 브라우저 앱 탭에서 callback 방식(위 '데이터 읽기'와 같음)으로 ['runBatchUi', JSON.stringify([pw, ops, apply]) ...]. 먼저 apply=false로 관리번호·경고 확인 후 true.
- 구조로 샘플을 넣을 때는 물질명도 같이 넣을 것(claude_ops.js는 물질명을 만들지 않음).

## v0.7.2 (2026-12-18)
- 정렬: numAsc/numDesc(관리번호 오름·내림, 회사별 묶음 안), 예전 'num'도 오름차순으로 처리.
- 고객사 선택: 샘플 폼 f_고객사_sel(등록 고객사 + '직접 입력…' → f_고객사 입력칸), custPickInit/custSelChanged. [제출 서류] sd_cust도 '직접 입력…' + sd_custIn. sdInit 기본 고객사 = 마지막 출고 → 샘플 고객사 → 동우.
- [제출 서류] 행: 고객사 필요서류에 없는 서류는 숨김(MSDS는 항상). 경고표지는 msdsMade(s)(샘플 MSDS정보 또는 MSDS이력에 같은 제품명) 전에는 비활성, 필요서류면 '필수', 아니면 '요청 시'.
- 데이터: 단량체 사전에 TFMB·DDM·ODA·6FDA·PMDA·BPDA·ODPA·NTDA·BPADA 추가(고분자 카드에 단량체 구조 표시는 monoView가 이미 함). 엘에스켐 출고사 대표·사업자번호 입력.
- v0.7.3: [신고면제] 탭 S.exCo를 샘플마다 다시 정함(S.exCoSid). buildCasCert(v, mol, stamp, {noStruct}) — 제품명 줄을 물질명 위에 추가, 고분자/구조 없음이면 '2. 화학구조 정보'와 그림 문단을 지우고 3→2, 4→3.
- v0.7.4: SOLV.NMP 추가(SOLV_ORDER에도 — liquid 플래그는 SOLV_ORDER로 붙음), SOLV_SHORT/ALIAS. 생식독성: H360… 0.3%↑ → 구분1B(신호어 위험, GHS08), H361… 3%↑ → 구분2. H360D 문구·P문구(HP=H351).
- 데이터: 엘에스켐-39~46 출고 제출형태 {t:sol,p:30,s:[NMP 70]}, 샘플 MSDS정보['엘에스켐|(30% NMP)'] 저장(2026-12-18 최초).
- v0.7.5: 기본 정렬 S.sort='numDesc'(Index 선택 상자도 맨 위·selected).
- v0.7.6: [신고면제] 탭 xd_cas(읽기 전용, 복사 버튼). 물질명 c4 + CAS c2.
- v0.7.7: MSDS ① 제품 .f.fi(제목 왼쪽 가로 배치, 3줄: 제품명·양식 / 성상·색상·분자량 / 권고 용도), .ctbl th 가운데·padding 축소, #m_pane_* margin-top 16px. 기록 .acts gap 8 + 삭제 margin-left 10. exDrag/exDrop(편집 모드·PDF만, 놓을 때 안내 오버레이), 기록 칸 아래 안내문.
- v0.7.8: 경고표지 buildLabel 개편 — A·E열/1·9행 여백(print area A1:E9, 테두리 잘림 방지), 행 높이 [6,20,29,36,56,9.7×3,6], 그림문자 33px, 공급사 3줄(C6:D8, 6pt, shrink) + 세로형 로고 T.logoHaninV(B6:B8), 안쪽 선은 아래쪽 thin 한 번만, 문구 칸 맨 위 3pt 빈 줄.
- v0.7.9: 신고면제 결과 select(e_결과: ''/기존물질/비대상) + 고유번호 칸(TABLES 신고면제에 '고유번호' 추가). exState 기존물질 → k '기존'(ok, '기존물질 · 면제 불필요 (KE-…)'), sampleEx·출고 만료 경고에서 유효처럼 취급, 자진확인서는 '기존물질이라 필요 없음'. readNotice: '기존화학물질' + KE-번호면 결과 기존물질·고유번호.
- v0.7.10: H361fd·H413 문구/순서/P/그림문자, classify 만성 구분4(chronic:4, 1+2+3+4 합 ≥25%), 사전 폼 수생 만성 구분4. 성분사전에 1-Ethylnaphthalene·3-Ethylbiphenyl·Diisopropylbiphenyl 등록(Soland-05 872492-20-1은 공개 자료 없어 미등록 → 자료없음).
- v0.7.11: buildLabel 테두리를 병합 영역 단위(R())로 지정 — ExcelJS는 병합 칸이 master 서식을 공유해서 셀별 지정 시 마지막 칸(D) 서식이 덮어써 왼쪽 선이 빠졌음. B4·B5 indent 1.
- v0.7.12: renderShipList — 출고 1건을 서류제출일·출고일 이벤트로 나눠 날짜 내림차순 한 줄씩(서류 제출 / 샘플 제출(수량·가격·형태) / 둘 다 없으면 요청). 줄 클릭은 그 출고 기록 수정.
- v0.7.13: openEx 새 기록 기관 기본값 = 샘플 고객사(custOf로 등록된 고객사일 때), 아니면 동우화인켐. 데이터: 228~231 신고면제 기관을 삼성디스플레이로 수정.
- v0.7.14: 경고표지 그림문자 31px, 왼쪽 8px·위 4px 띄움, 안쪽 선 thin 회색(FF8C8C8C).
- v0.7.15: Docs.resetTemplates() — 양식 업로드 후 템플릿 캐시 비움, 보증서 생성 시 sdcGuar 없으면 한 번 다시 받음.
- v0.7.16: MSDS 하단 m_from에 [☰ 목록으로](navTo('list'), 미저장 확인 포함) + 기존 [← 샘플로 돌아가기].
- v0.7.17: m_from을 MSDS 헤더 제목 옆으로 이동, [목록으로] 제거, 버튼 문구 '← 한인-228로 돌아가기'.
- v0.7.18: buildSdcGuarantee — v.대표를 E74·E96(C/D/F/G 비움), 직인: 양식에 image2 있으면 교체, 없으면 sdcAddStamp로 drawing1에 G열 oneCellAnchor 2개(행 72/94 기준, 56px). sdcRun은 출고사 직인(없으면 한인 T.stamp) 전달, 없으면 확인 메시지.
- v0.7.19: SDC 직인 67px, H열+14px("또는" 위), 행 오프셋 4/27px.
- v0.7.20: deliver() — xlsx PDF 시 xlsxPages()로 rowBreaks·인쇄영역 읽어 쪽 범위 전달 → 서버 toPdf(opt.pages) 쪽마다 gid=0(실패 시 openById) r1/r2/c1/c2·scale=4로 내보내고 배열 반환 → 클라이언트 pdf-lib로 합침. 페이지 나누기 없는 엑셀은 예전대로.
- v0.7.21: Index.html @media(max-width:640px) — #side 아래 고정 탭바(58px), #tabs·#kinds 가로 스크롤, 검색 맨 위, 카드 2열(구조 112px, 번호·이름 세로), 모달 전체 화면·헤더 sticky, #form left:0.
- v0.7.22: 640px 이하 카드에서 .chem·.cas 숨김.
- v0.7.23: .struct .sv 100% 채우고 svg width/height 100%(viewBox로 축소) — .sv에 크기가 없어 svg가 240px 그대로 잘리던 문제. 모바일 .struct 120px·위 24px 여백(상태 배지 자리).
- v0.7.24: doGet setFaviconUrl(raw.githubusercontent …/assets/icon192.png) — 로고 h 마크 아이콘(assets/icon192·512).
- v0.7.25: 휴대폰 배치 조건 (max-width:640px) 또는 (pointer:coarse and max-width:1000px), #grid auto-fill minmax(max(150px,(100%-24px)/4)) → 2~4열.
- v0.7.26: classify hl에서 H314 있을 때 H318 빼던 필터 제거(SDC 요청: H318 기입 누락).
- v0.7.27: H314일 때 눈 구분1 분류는 있었는데 hs에 H318을 안 넣던 것이 진짜 원인 → else 분기에 hs.add('H318'). classify 끝에 분류 줄↔H코드 자체 점검(빠지면 flags).
- v0.7.28: classify에 put(label, ...codes) 도입 — 모든 분류는 put으로만 추가(cls.push 직접 사용 없음), v0.7.27 자체 점검 제거.
