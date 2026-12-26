# Local Writing Tools · 브라우저에서 쓰는 글 도구

| Tool | When to use it |
| --- | --- |
| [Text Compare · 두 글 비교](text-compare.html) | Find added and removed lines in two drafts. Paste text or open UTF-8 TXT/Markdown. |
| [Text Cleanup · 줄바꿈 정리](text-cleanup.html) | Clean pasted text from PDFs, slides, or email. Preview first, then copy or download. Joining wrapped lines is optional. |
| [Canvas Manuscript Export · 캔버스 원고 변환](index.html) | Turn selected text cards in a JSON Canvas into one ordered Markdown document. |

**Use offline:** choose **Code → Download ZIP** on GitHub, unzip it, then open the relevant HTML file in your browser. The links above show source code on GitHub. No account, plugin, external AI, or upload is needed to run the tools.

**오프라인 사용:** GitHub 상단 **Code → Download ZIP**으로 받고 압축을 푼 뒤 원하는 HTML 파일을 브라우저로 여세요. 표의 링크는 소스 코드로 연결됩니다. 도구를 쓸 때 가입, 플러그인, 외부 AI, 파일 업로드가 필요 없습니다.

## Canvas Manuscript Export

Open `index.html` in a modern browser, even offline. Pick `example.canvas` or your own UTF-8 JSON Canvas file. Keep the desired text cards checked, use the arrows to adjust their order, review the preview, and save Markdown. Default ordering is top to bottom by card origin, then left to right at the same height; arrows and groups do not determine order. The converter joins checked Markdown text with two line breaks. It does not read vault files, follow links, retain input after the page closes, or upload anything. Max source size 16 MiB and 10,000 nodes. Preview is shortened for large drafts; export is not. No Obsidian installation required.

`index.html`을 최신 브라우저에서 여세요. 오프라인에서도 작동합니다. `example.canvas` 또는 UTF-8 캔버스 파일을 열고, 필요한 카드만 남겨 화살표 버튼으로 순서를 조정한 후 Markdown을 저장하세요. 기본 순서는 카드의 위쪽 좌표 기준 위→아래, 높이가 같으면 왼쪽→오른쪽입니다. 연결선과 그룹은 순서에 영향을 주지 않습니다. 선택된 텍스트 사이에는 빈 줄 하나를 넣습니다. 보관함 파일을 열거나 외부 링크에 접속하지 않고, 입력을 저장하거나 전송하지 않습니다. 파일 16 MiB와 노드 10,000개까지 지원합니다. 긴 원고는 미리보기만 줄이며 내보내기에는 원문이 들어갑니다.

This is an independent utility; it is not affiliated with Obsidian.
