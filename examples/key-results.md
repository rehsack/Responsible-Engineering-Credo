# Responsible Engineering Credo — With Exemplary Key Results

## Foundation

We take full responsibility for every line of code we commit — regardless of its origin.

## Values

- Accountable authorship over anonymous generation
- Enforced over promised quality
- Predictable over assumed behavior
- Guaranteed over promised data integrity
- Personal liability over diffuse responsibility
- Informed consent over tacit assumption

## Objectives & Exemplary Key Results

### O1: Accountable Authorship

No code reaches production without an identifiable person taking full responsibility for it.

Exemplary KRs:
- All commits are cryptographically signed
- Every merge request has a traceable chain of responsibility (author, reviewer, approver)
- No code is included in a release without an identifiable person accountable for it

### O2: Enforced Quality

No code reaches production that has not passed all organizational and technical guardrails.

Exemplary KRs:
- Merge request policies are technically enforced (e.g. 2 approvers from at least 2 different teams, configured by enterprise admin, not overridable by team leads)
- Automated QA baseline runs before every merge (pre-commit hooks, static analysis, security scans, fuzzing)
- Review rules are organizationally defined and technically enforced — not optional

### O3: Predictable Behavior (Safety)

System behavior is predictable and the prediction accuracy is quantified.

Exemplary KRs:
- A documented failure probability exists for every failure mode
- Threat modeling and failure mode analysis are completed before deployment
- Test scenarios cover defined operational boundaries and coverage is quantified

### O4: Guaranteed Data Integrity (Security)

Data integrity and data sovereignty are guaranteed and the guarantee is quantified.

Exemplary KRs:
- It is demonstrable that no external data can be injected as internal data (injection, prompt injection, model poisoning)
- It is demonstrable that no internal data can leak uncontrolled to the outside (data exfiltration)
- Guarantees are regularly verified through penetration tests and audits

### O5: Personal Liability

The potential for harm — physical, material, and existential (including employability) — is quantified before deployment, insurable, and accepted by an identifiable person. This person is prepared to make restitution for their share of any damage caused, whether financially or through social contribution.

Exemplary KRs:
- A risk quantification exists before every deployment, specifying damage potential in number of affected persons and monetary equivalent
- The risk is insurable — if no insurer will cover it, it does not go to production
- An identifiable person has signed off on the risk assessment

### O6: Informed Consent

Users can learn, in comprehensible form, what risks they are exposed to before use, and can give informed consent or decline.

Exemplary KRs:
- The risk quantification from O5 is accessible to users in comprehensible form — not as a 200-page legal document
- Declining is a genuine option without total loss of functionality
- Users can request a human fallback where the domain requires it
