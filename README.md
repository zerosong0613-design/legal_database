# Legal Knowledge Archive

`아이디어 시안 · Idea prototype` · 예시 데이터만 · sample data only

법무 문서마다 쟁점·위험 메모를 붙이고 AI 요약을 읽습니다. SharePoint 문서함을 본떠 만들었습니다.

Attach issue and risk memos to each legal document and read AI summaries, modelled on a SharePoint document archive.

- **만든 도구 · Built with:** Single HTML file, vanilla JavaScript
- **다른 시안 · More prototypes:** [zerosong0613-design](https://github.com/zerosong0613-design)

## 왜 만들었나 · Why

사내 법무팀 문서는 문서함 폴더에 쌓이지만, 그 문서를 보고 내린 판단과 위험은 따로 남지 않아 다음 사람이 처음부터 다시 읽어야 합니다. 문서마다 쟁점·판단·리스크·향후 참고 메모를 붙이고 사건 단위로 모아 보려고 만들었습니다.

An in-house legal team's documents pile up in shared folders, but the calls and risks behind them are not written down, so the next person has to read everything again. This attaches issue, judgment, risk and follow-up notes to each document and gathers them by matter.

## 화면 · Screens

- **대시보드:** 진행 중 사건, 중요 문서, 메모가 달린 문서 수와 최근 등록 문서·최근 팀 활동을 봅니다 · See counts of active matters, important documents and documents with notes, plus recent documents and team activity.
- **중요 문서 / 내 담당:** 중요도 High 문서, 내가 담당한 문서와 사건만 모아 봅니다 · Show only high-importance documents, or only the documents and matters you own.
- **사건/사무 분류:** 연도·사건별 폴더를 따라 문서 목록을 검색·필터하고, 여러 건을 골라 담당자 변경·태그 추가·CSV 내보내기를 합니다 · Browse year and matter folders, search and filter the document list, and bulk change owner, add tags or export CSV.
- **문서 상세:** 문서 정보와 핵심 쟁점·실무 판단·리스크 포인트·향후 참고 네 칸 메모를 쓰고, 같은 사건·같은 유형 문서를 봅니다 · Read document details, write the four notes (key issue, judgment, risk, future reference), and see related documents.
- **사건 요약:** 사건 정보·관련 문서·사건 메모를 보고, AI 요약과 AI 질문을 쓰며 텍스트 보고서로 내보냅니다 · See matter info, related documents and matter notes, use AI summary and AI questions, and export a text report.
- **설정:** SharePoint 연동, AI 연동, 카테고리 관리, 사용자 권한, 태그 관리 탭이 있습니다 · Tabs for SharePoint connection, AI connection, categories, user roles and tags.

## 써 보는 순서 · How it works

1. 왼쪽 사건/사무 분류에서 사건 폴더를 열거나 + 문서 등록으로 문서를 추가합니다 · Open a matter folder from the left-hand list, or add a document with + 문서 등록.
2. 문서를 눌러 상세 패널에서 네 칸 메모를 적습니다. 문서 유형별 템플릿을 불러올 수 있습니다 · Click a document and write the four notes in its detail panel, starting from a template for that document type if you like.
3. 사건 요약에서 사건 메모를 남기고, AI 연동을 설정했다면 AI 요약을 만든 뒤 보고서로 내보냅니다 · Add matter notes in 사건 요약, generate an AI summary if AI is set up, and export the report.

## 시안 범위 · Prototype scope

- **되는 것 · Works:** 문서·메모·사건 메모·태그·카테고리는 브라우저 localStorage에 저장되고, 검색·필터, 일괄 작업, CSV와 텍스트 보고서 내보내기가 됩니다. AI 요약·AI 메모·사건 질문은 설정에서 Azure OpenAI 주소와 키를 넣어야 동작합니다 · Documents, notes, matter notes, tags and categories are saved in browser localStorage, and search, filters, bulk actions and CSV and text report export work. AI summary, AI notes and matter questions need an Azure OpenAI endpoint and key in settings.
- **예시·미완성 · Sample or not built:** 처음 열면 예시 사건·문서·메모가 들어 있습니다. SharePoint 연결과 동기화 버튼은 완료 메시지만 띄우고 실제로 연결하지 않으며, 로그인 없이 관리자 한 명으로 고정돼 있고, 파일을 골라도 이름과 크기만 기록합니다. src 폴더의 Next.js 화면은 목업 데이터만 보여 주는 별도 시안입니다 · It opens with sample matters, documents and notes. The SharePoint connect and sync buttons only show a success message without connecting, there is no login and the user is fixed as one admin, and picking a file only records its name and size. The Next.js screens in src are a separate mock-data-only draft.
