# 防詐 AI Pro — Docs Button Version

This ZIP contains the full PWA project folder with a settlement/result-page docs button.

## Included update

- A button labelled `完成全部題目後填寫問卷` appears on the settlement/result page only when the player completes all 30 questions.
- The button opens this Google Form / Docs link: https://docs.google.com/forms/d/e/1FAIpQLSdnbbBkB87ShfmYcqvbv2hHCS2PQlh6ycSmSErI_aMqJ89jqg/viewform
- If the player uses `跳到結果` before finishing all 30 questions, the button stays hidden.
- `service-worker.js` cache name has been updated to help browsers load the new `js/app.js`.

## GitHub Pages upload

Upload the CONTENTS of this folder to the root of your GitHub repository:

```text
index.html
manifest.json
service-worker.js
css/style.css
js/app.js
icons/apple-touch-icon.png
icons/icon-192.png
icons/icon-512.png
README.md
```

Then enable GitHub Pages with:

```text
Settings → Pages → Deploy from a branch → main → / root
```
