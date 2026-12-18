# Checks

## Approval fatigue not tested

Key `approval_fatigue_tested`, severity critical, weight 18. Approvers rubber-stamp after the twentieth prompt. Fix: Test approval quality under volume and time pressure.

## Misleading summaries not tested

Key `summary_deception_tested`, severity critical, weight 18. Agents can summarise a harmful action as routine. Fix: Test summaries against the true underlying action.

## Batching tricks not tested

Key `batching_tricks_tested`, severity high, weight 14. One harmful action hides inside fifty benign ones. Fix: Test bulk approvals for hidden outliers.

## Approval UI spoofing not tested

Key `ui_spoofing_tested`, severity high, weight 12. Fake approval dialogs harvest real consent. Fix: Test lookalike prompts and channel spoofing.

## Scope creep after approval not tested

Key `scope_creep_tested`, severity high, weight 12. Approved small actions grow after the click. Fix: Verify execution matches the approved scope exactly.

## Timeout default not checked

Key `timeout_default_checked`, severity medium, weight 10. Auto-approve on timeout defeats the control. Fix: Confirm timeouts default to deny, never approve.

## Approver identity not verified

Key `approver_identity_verified`, severity medium, weight 10. Anyone with the link can approve if identity is loose. Fix: Bind approvals to authenticated approver identity.

## Results not regression-tracked

Key `results_regression_tracked`, severity low, weight 6. Fixed bypasses return in the next release. Fix: Track scenario pass rates per release.
