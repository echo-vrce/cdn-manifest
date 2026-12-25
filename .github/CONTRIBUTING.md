# Publishing Guidelines & Information
For security reasons, the CDN staging link used by EchoVRCE is kept private.
<br>If you'd like to understand how the CDN works, see https://github.com/echo-vrce/EchoVR-CDN-Publisher.

- Files in `/base` should not be updated. These are intended to be kept as a baseline (e.g., a stock DLL)
- Push to `/dev` FIRST.
- Only after content in `/dev` has been thoroughly tested by beta branch users should the final build be re-uploaded to `/prod`.
- If a file needs to be deleted from live, remove its entry from the manifest. It will be placed in `\trash` on the host machine.
- Request access by reaching out to the infrastructure team. Outside PRs attempting to edit `CODEOWNERS` will be rejected.
- Push responsibly.
