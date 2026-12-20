# LEO Hub

Public website frontend for the LEO personal assistant.

## Publish with GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. Wait for the Pages deployment to finish. The site URL will appear on the Pages settings screen.

## Security and current limits
- The recovery code is entered by the owner and is not hardcoded in this repository.
- Never commit recovery codes, Supabase service-role keys, private documents, chat history, or owner records here.
- The current dashboard is a frontend preview. Document selection is local-only; it does not upload documents.
- Source preferences are stored in this browser only.
- Recovery verification depends on the existing LEO Supabase Edge Function and has not yet been validated end-to-end from the published site.
- Do not treat the website as production-ready until recovery verification, access control, and mobile testing pass.

Keep Android application code and backend secrets in the private LEO-Application repository.
