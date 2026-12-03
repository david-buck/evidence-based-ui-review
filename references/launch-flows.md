# Sign-up and new features

## Sign-up

Map the path from intent → required account/verification steps → first meaningful result. Distinguish account creation, eligibility, access and first success. Identify repeated entry, unnecessary early asks, verification dead ends, expired codes, existing-account collisions and what users lose when they back out. Consider showing an honest preview before sign-up or deferring optional setup. Preserve mandatory authentication, consent and security gates; don't assume anonymous access or persistence. Where relevant check [WCAG 2.2 redundant entry](https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry.html) and [accessible authentication](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html). These are accessibility references, not causal evidence.

Example: optional profile fields precede a required eligibility step. Try preview or expectation-setting → required fields and eligibility in the order the system permits → first useful task → optional profile. If verification interrupts the flow, name what to do next and what is saved only if verified. Measure eligible users reaching first success, then inspect verification retry and support patterns separately from sign-up completion.

## New features

Identify the audience, trigger, entry point, first useful task and needed prerequisites. Distinguish announcing a feature, discovering it when relevant, learning it while doing it and configuring it permanently. Cover new versus existing users and roles or disabled states, including people who dismiss the prompt or never open it. Prototype exact trigger, action, exit, re-entry and success state. An optional feature shouldn't hijack an unrelated task. If a permission is needed, make the purpose clear at the moment of use and design for denial. See [Android's permission guidance](https://developer.android.com/training/permissions/requesting) when relevant, without assuming other platforms behave the same way.

Example: a workspace launches saved views. Compare a one-off modal at next login with a contextual “Save this view” prompt after filtering, plus a persistent entry in the views menu. State what is saved and who can see it. Verify what a restricted role sees. Judge by eligible users successfully saving and re-opening a useful view, plus repeat use where it matters. Watch for interruptions to the original task and unintended sharing. A feature announcement may still be the right primary surface for a breaking change with a deadline.
