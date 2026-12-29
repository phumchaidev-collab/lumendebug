## Secret safety

- Inspect configuration by variable name and presence only. Never display values, dump the environment, source untrusted files or include secrets in agent context, logs, examples or commits.
- Before publishing from each clone, review the hook and run `python3 .githooks/pre-push --install` with Git and Gitleaks v8.30.1 or newer. Preserve existing hooks. Run both checks with the same input if they need to coexist.
- Fetch the destination base and run redacted Gitleaks on **every outgoing commit before every push**. For API uploads, scan the exact proposed commits locally before sending any object with `python3 .githooks/pre-push --scan TIP_SHA BASE_SHA` using full IDs. Omit the base for a new root. Stop on findings, missing tools or incomplete scans. Never bypass the check.
- Enable and verify GitHub push protection wherever available. Report any gaps. Keep local dotenv files private and use placeholder-only templates. If exposure is suspected, alert the owner privately and arrange immediate credential rotation.
