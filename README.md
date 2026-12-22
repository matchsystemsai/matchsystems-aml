# MatchSystems AML

MatchSystems AML checks a crypto wallet address or a blockchain transaction and reports the AML risk. Address checks and transaction checks cover Bitcoin, Ethereum, and Tron. Sign in with your Match Systems account. The plugin connects Claude to the Match Systems server and teaches it how to run a check, compare the result with the recommended category limits, and write the reply.

A finished check uses one check on the signed-in account. The result is a risk indicator. It is not a legal, sanctions, or compliance decision.

The plugin sends the blockchain name and the wallet address or transaction hash to the Match Systems server at https://mcp.matchsystems.com/mcp. Match Systems stores the result with the signed-in account so it can be opened later in check history.

Support: info@matchsystems.com

Privacy policy: https://matchsystems.com/privacy-policy

Terms: https://matchsystems.com/terms

## What is included

- `screen-address` checks one wallet address.
- `screen-transaction` checks one transaction hash.
- `aml-report` checks a confirmed list of addresses and writes one summary. Each finished address check uses one check.

The server is remote. This folder does not run a local program, and it does not contain an API key or a password.

## Install in Claude Code

```
/plugin marketplace add matchsystemsai/matchsystems-aml
/plugin install matchsystems-aml@matchsystems
```
