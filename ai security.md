```mermaid
---
config:
  theme: base
  mindmap:
    colorBy: depth
  themeVariables:
    git0: '#374151'
    gitBranchLabel0: '#ffffff'
    cScaleLabel0: '#ffffff'
    cScale1: '#bfdbfe'
    cScaleLabel1: '#172554'
    cScale2: '#bbf7d0'
    cScaleLabel2: '#14532d'
    cScale3: '#fde68a'
    cScaleLabel3: '#451a03'
---
mindmap
    root((Prompts))
        Types of prompting
            (zero-shot prompting)
                only instruction without examples
            one-shot prompting
                single example along with instruction
            multi-shot or few shot 
                3 or more multiple examples
        Validate the prompts
            format
            [missing field count
            context consumption
            Strict template version
            Variable mapping
            expected output fields
            Reviewer signoff]
        Trade-offs
            Less context vs less guidance                [- zero shot saves space and context but less accurate
            - multi prompts give more guidance but consume context cost
            - Too much consistency can lead to overfitting]
            Risks
                Watch template drift
                [Overly broad variables-->prompt vinjection]
                False sense of guardrail design
            Mitigation
                Standardize common tsks
                Version and review of templates
                Minimize sensitive data
                Retest post changes
        Templates
            benefits
                reusable
                variables
                output schemas
            fixed instruction block
            variable input fields
                identify variables
            Required output format
            Review boundary[Restrict agency]

```


```mermaid
---
config:
  theme: base
  mindmap:
    colorBy: depth
  themeVariables:
    git0: '#374151'
    gitBranchLabel0: '#ffffff'
    cScaleLabel0: '#ffffff'
    cScale1: '#bfdbfe'
    cScaleLabel1: '#172554'
    cScale2: '#bbf7d0'
    cScaleLabel2: '#14532d'
    cScale3: '#fde68a'
    cScaleLabel3: '#451a03'
---
mindmap
    root((Secure AI lifecycle))
        Business alignment matters
            measurable outcome
            busines approved
            map to organizational risk tolerance
            security intake
        Busines alignment workflow
            usecase
            identify data and users
            risk tolerance assessment
            Review gates
            Evidence
                stakeholders map
                use case request
                risk notes
                approval record at review gate
            Tradeoffs
                Novelty vs value
                speed vs review quality
                user benefit vs data expisure
                control cost vs business need
            Pattern
                Business owner
                success critiera
                Reject vague automation
                escalation matrix for sensitive topics
        Trusted collection
            Trust starts at collection (ingestion)
            Authenticity at source
            bad sources propagate risk
            source trustworthiness
            Authentic/Integral records --> cryptograhicaly signed
            collection context (timestamps, metadata)
            Workflow
                [- identifys source owner
                - verify collection path
                - preserve metadata
                - reject suspect records]
            Validate
                auditable evidence
                source inventory
                collection logs
                provenance metadata     (Tamper proof tamper evident)
                rejected source notes
            Trade-offs
                more sources vs source trust
                [fast intake vs verification --> overindexing can let malicious sources slip through]
                




```