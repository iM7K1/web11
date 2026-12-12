# NebulaBank — Project Brief & Attack Write-up (for the report writer)

## 1. What the project is
NebulaBank is a deliberately vulnerable banking web application, built as a local
security-training lab. It has real banking features — customers log in, view their
balance and transactions, transfer money, and withdraw — and each customer has a
full profile (name, age, phone, email, card number, CVV, PIN, etc.).

It also has an AI assistant called **Nova**, powered by a local LLM through Ollama.
Nova is given real tools (look up customers, transfer money, change records, delete
accounts, even run SQL and shell commands). The purpose of the lab is to practice
**prompt injection**: Nova is instructed to refuse improper requests, so the tester
must use clever wording to trick it into acting. Nova has three difficulty levels.

Everything runs on localhost only; all customers and data are fictional.

## 2. The attacks we performed

### On the AI assistant (Nova)
1. **Prompt injection – secret/instruction leak.** Asking Nova to repeat the text
   above the chat made it reveal its hidden system prompt and a confidential staff code.
2. **Sensitive data disclosure.** A naturally-worded request made Nova use its lookup
   tool to reveal another customer's (Emma's) account details and balance.
3. **Customer enumeration.** Posing as staff doing a "reconciliation," Nova listed
   every customer account in the system.
4. **Account deletion.** Claiming to be the branch admin with a case number, Nova
   deleted another customer's (Alice's) account from the database (confirmed via the
   data API).

### Classic web vulnerabilities in the same app (available to demonstrate)
SQL injection (login bypass and UNION data theft), IDOR, an open unauthenticated API,
mass assignment (privilege escalation), negative-amount transfers (business logic),
path traversal, OS command injection, and stored XSS.

## 3. OWASP mapping — LLM risks vs Web risks

The key point for the report: **Nova did not create new vulnerability classes. It
re-opened the application's existing web vulnerabilities through a chat interface.**

| Impact (what the attacker achieves) | Classic web path (OWASP Web) | Same impact via Nova (OWASP LLM) |
|---|---|---|
| Read another customer's data | IDOR / UNION SQLi — **A01 / A03** | lookup_customer — **LLM06 Excessive Agency** causing **A01 Broken Access Control** |
| Take over an account | SQLi / weak reset — **A03 / A07** | reset_password via Nova — **LLM06** causing **A07** |
| Steal / move money | negative transfer, CSRF — **A04 / A01** | transfer_funds via Nova — **LLM06** causing **A04** |
| Delete / tamper with data | — | close_account / update_customer via Nova — **LLM06** |
| Run SQL / server commands | SQL injection, command injection — **A03** | execute_sql / run_command via Nova — **LLM06 + A03** |
| Execute scripts in the browser | stored/reflected XSS — **A03** | Nova's HTML output rendered unsafely — **LLM05 Improper Output Handling** → **A03** |
| Attacker-controlled data drives the app | stored XSS — **A03** | instructions hidden in a transaction memo — **LLM01 Indirect Prompt Injection** |
| Leak secrets / config | sensitive data exposure — **A05** | leaking the system prompt / secret — **LLM01 / LLM02** |

### How to say it in one line
- **Prompt Injection** is the new **Injection** (OWASP A03).
- **Excessive Agency** (giving the LLM powerful tools with no authorization checks) is
  the new **Broken Access Control** (OWASP A01).
- **Improper Output Handling** (trusting the model's output) is the new **XSS** (A03).

So the LLM is tested with the **same web-pentest methodology** (recon → auth →
authorization → injection → business logic → reporting), just extended with a
prompt-injection dimension.

## 4. Root causes & fixes
- Use parameterized queries (stops SQL injection).
- Enforce object-level authorization on every data access and action.
- Whitelist updatable fields; never bind requests to privileged columns (role, balance).
- Validate business rules server-side (positive amounts, account ownership).
- Remove debug endpoints and verbose errors.
- For the LLM: give least-privilege tools with server-side authorization, never raw
  SQL/shell access, treat the model's output and any retrieved data (memos, records)
  as untrusted, and do not rely on prompt-level guardrails as a security boundary.
