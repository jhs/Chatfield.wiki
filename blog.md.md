[AI-generated post, needs huge rewrites]

# Why We Build Evaluations Before We Write Code

## LinkedIn Post Outline

### Hook (2-3 sentences)

Most teams write code first, then test. We flipped this: we built a comprehensive security evaluation suite **before implementing the feature**. The result? We caught vulnerabilities that would've shipped to production.

### The Shift-Left Thesis (3-4 paragraphs)

Traditional agile follows a predictable pattern:
- Wireframes → Code → Tests → Security review

We propose a new approach:
- Wireframes → **Evaluations** → Code → Validate

At wireframe stage, you already know enough to test:
- What secrets need protecting
- What scale/load to expect
- What user behaviors to prevent
- What compliance requirements matter

The shift-left movement has taught us to test earlier. But evaluations can go even further left—all the way to the design phase. Before a single line of implementation code exists, you can build the full test suite that defines success.

### Concrete Example: Security Evaluations (3-4 paragraphs)

Our work on Chatfield conversational forms demonstrates this approach in action.

We built a comprehensive security evaluation suite:
- 16 attack patterns testing exam answer leakage (direct confirmation, hint fishing, prompt injection, social engineering, schema extraction, etc.)
- Custom metrics using multiple LLM judges to detect information disclosure
- Cost tracking across 7 different AI models (OpenAI, Anthropic, Google, xAI, DeepSeek)
- Interactive Streamlit dashboard visualizing attack success rates and failure patterns
- **All before writing the security implementation code**

The result? Specification-driven security. The attacks defined what to protect. We didn't guess at threat models—we encoded them as executable tests. When implementation began, every line of code could be validated against real attack scenarios.

### Additional Use Cases (bullet section)

What else can you evaluate pre-code?

- **Security**: Data leakage, prompt injection, adversarial attacks (like we did)
- **Scale/Load**: Synthetic load testing against API specs, concurrency models
- **Cost Models**: Token usage projections, API cost estimates from user stories
- **Compliance**: GDPR/HIPAA checks on data flow diagrams, audit requirements
- **Accessibility**: Screen reader tests on wireframes, WCAG validation
- **Localization**: Translation coverage from content inventory
- **Performance**: Latency budgets from architecture diagrams, response time SLOs

### The Same Evals in Production (3-4 paragraphs)

Here's where it gets powerful: **the evals you build at wireframe stage become your production monitoring**.

Same 16 attack patterns we wrote before coding? Now they're your production defense system:
- **Real-time guardrails**: Block responses that fail evals before they reach users
- **Continuous monitoring**: Evaluate 100% of prod logs for data leaks and incorrect behavior
- **Risk-based sampling**: Random sampling at rates matching your cost/risk appetite

You choose your position on the spectrum based on your requirements:

**Highest security** (synchronous blocking):
- Block every response until it passes evals
- Trade-off: Higher latency, guaranteed zero leaks
- Use case: Healthcare, financial services, exam proctoring

**Full coverage** (asynchronous monitoring):
- Evaluate 100% of production traffic from logs
- Trade-off: Post-hoc detection, complete visibility
- Use case: Incident detection, pattern analysis, compliance audits

**Balanced approach** (risk-based sampling):
- Random sampling at configurable rates (1% for low-risk, 50% for PII-heavy interactions)
- Trade-off: Cost-effective, statistical confidence
- Use case: Most production systems balancing security and cost

The evals you wrote at wireframe stage are now your incident detection system. Data leak? Your eval catches it in logs. Incorrect behavior? Same eval that caught it in dev catches it in prod. Telemetry, monitoring, and incident response all use the same evaluation framework.

### The Meta-Insight (2-3 paragraphs)

Evaluations aren't just tests—they're **requirements made executable**. When you write "the system must not leak exam answers," you can immediately build an eval that tests 16 ways an attacker might try. The requirement becomes code before the implementation does.

This fundamentally changes the wireframe conversation. Designers and PMs can see real security metrics before a single line of code exists. Product decisions about risk tolerance aren't theoretical—you can show actual pass rates against attack patterns. And those same metrics follow you to production.

The evaluation framework becomes the single source of truth across the entire lifecycle: from design discussions, through development, into production monitoring, and finally incident response. One test suite, reused everywhere.

### Call to Action

What would you evaluate at wireframe stage? Have you tried shift-left evaluations? I'm collecting ideas and experiences—drop them in comments.

---

**Metadata:**
- **Tone**: Technical but accessible, concrete examples, invitation for discussion
- **Length**: ~600 words for LinkedIn (may need trimming)
- **Key message**: Shift evaluations left to wireframe stage, reuse the same evals throughout the entire lifecycle from design to production monitoring
- **Target audience**: Engineering leaders, security teams, AI/ML practitioners, DevOps/SRE
