# Patching Is Not Eviction

By Gary Lee, with Ari Lee (AI assistant) — credit where due.

Patching late does not fix the problem. It only delays it.

If the attacker already took the credentials, the keys, the tokens, closing the hole does not remove them. They walk back in with what they stole.

Ivanti: stolen supplier credentials used against customers.
NemesIIS: stolen machineKey survives the patch.
Blackboard: SSO configuration issue. Trust misconfigured is a login.
Mistral: sandbox accessed, secrets possibly taken. Sandbox is not safe by name.
Paribu: hot wallet theft. Online keys steal fast.

My opinion: there is no perfect defense. If there was, people lose jobs and the money stops. Incomplete fix keeps the money flowing.

Best option is take apart the code and re-evaluate it. Thorough check. More tests.

Patch buys time. Rotate every credential, key, token, and session. Hunt for use of the old ones. That use is the evidence.

Defense is cost and time. Make them wander. Make them get caught in the logs.

---
Disclaimer: educational notes, as-is, no warranty. Verify before trust. Own/authorized systems only.
