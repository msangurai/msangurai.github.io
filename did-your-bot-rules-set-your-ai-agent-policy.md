# Did your bot rules set your AI agent policy?
A customer sends an AI agent to make a purchase. Your bot defenses detect automation and block it. The control worked as designed. Did it stop fraud or turn away a customer?
If all you know is that you blocked a bot, you can’t tell.

Your business may already have an AI agent policy. Your bot defenses wrote it for you.

The order of your checks matters. If a bot rule blocks the agent first, your fraud team may never get to evaluate the purchase. Meanwhile, a fraudulent agent presenting a valid account token could get through.
Know Your Agent (KYA) links an agent to a verified customer, checks what the customer authorized, and assesses fraud risk for each action. But how many of these checks does your checkout already perform?

## What does a bot block tell you?

Bot detection can identify automation. On its own, it can’t tell you whether a verified customer authorized the purchase.
That distinction matters as agent traffic grows. Cloudflare reported a <a href="https://cloudflare.net/news/news-details/2026/More-than-10-Million-Developers-Are-Building-on-Cloudflare/" target="_blank" rel="noopener">1,700% year-over-year increase</a> in daily requests from AI agents on its network in 2026. How many of those requests represent purchases your business would welcome? A network traffic figure can’t answer that question.

Start closer to home. What happens when an agent reaches your checkout?

| What your control does	| What you could be missing |
| --- | --- |
| Blocks automated traffic	| A customer authorized the agent to buy something from you. |
| Requests extra verification	| A legitimate agent can’t complete a check designed for a person. |
| Accepts a valid account token	| A fraudulent agent inherits the trust you placed in the account. |

A block costs you a sale. An unnecessary verification step adds expense and still prevents the purchase. Trusting a valid account alone exposes you to fraud.

A count of blocked bots tells you how often a rule fired. It can’t tell you how much fraud you prevented or how much business you lost.

## How do you audit AI agent traffic?
Consider a routine purchase a customer might ask an AI agent to complete. Have fraud, product and engineering trace it through checkout together.
- **Identify the traffic**. Can you distinguish AI agents from other bots, even when they don’t identify themselves? Can you compare approvals, extra checks and blocks by agent type?
- **Trace the decision**. Which rule acted first? Did it end the transaction before your system could check who sent the agent and what they authorized?
- **Check the evidence**. For approved payments, did you verify the agent’s permission to make the purchase or only the account it used?
Suppose a bot rule stops every automated purchase. Ask engineering to walk through what would happen if the agent arrived with proof that the customer had authorized the order.

Would your system ever get a chance to verify it?

If the answer is no, review the rule first.

## How should you evaluate AI agent purchases?
Which of these four checks did your system complete before approving or blocking the order you traced?

| Capability	| What it contributes |
| --- | --- |
| Agent detection	| Identifies and classifies agent and bot traffic, even when agents don’t identify themselves. |
| Identity verification	| Establishes who operates the agent and which verified person or business it represents. |
| Authorization verification	| Confirms that the customer authorized this purchase and that the permission is still valid. |
| Fraud risk assessment	| Evaluates the specific transaction for fraud risk, including signs of impersonation or replay. |

At checkout, a cryptographically verifiable credential can help establish who an agent represents and what it’s authorized to do. Businesses can check whether the credential is valid, whether the requested purchase falls within the customer’s permissions and whether those permissions have been revoked.

## Would you still block that purchase?
With a KYA strategy that combines reusable credentials with transaction-level fraud intelligence, your business could evaluate that purchase against its own risk thresholds.
- **Approve** a purchase when the agent’s identity and permissions are verified and fraud risk is low.
- **Request** additional verification when evidence is incomplete or the transaction raises concerns.
- **Deny** a purchase when the agent exceeds its authority or fraud risk exceeds your threshold.

A valid credential alone doesn’t guarantee a safe transaction. Evaluating the customer’s and operator’s history, along with signs of impersonation or replay, helps determine whether the purchase should proceed.

**Your bot defenses may already be deciding which customers get through checkout. A KYA strategy puts that decision back in your hands.**
