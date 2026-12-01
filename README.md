# healthq-escalation-notifier

A small consumer of HealthQCopilot's `escalation.required` event, which would turn an escalation into a notice to the person on call. It exists for stage 7 of the live test of [agentic-spec-kit](https://github.com/imatiqul/agentic-spec-kit): a child spec in a second repository, which a parent spec in [HealthQCopilot](https://github.com/imatiqul/azure-ai-cloud-healthcare) names and reads at a pinned commit.

Nothing real goes into this repository: no patient data, no secret. Every event and notice here is synthetic.

The kit is installed with the Lite profile, at agentic-spec-kit's `eee22a0`. Its gates are G1 (the spec), G3 (the plan) and G5 (the implementation). A gate is approved only by an approving pull-request review that carries the gate's line, by a person that `.specify/agentic/roles.yml` lists.
