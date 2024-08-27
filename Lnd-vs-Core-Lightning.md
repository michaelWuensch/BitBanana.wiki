The user experience with BitBanana may vary depending on whether you operate an LND node or a Core Lightning node.
Currently, LND nodes deliver a superior experience with BitBanana, as Core Lightning nodes are missing some functionalities.

**Drawbacks when using Core Lightning:**
- Incoming unconfirmed transactions are not recognized and therefore not reflected in the balance
- Transaction history does not display on-chain transactions (only for versions prior to 24.05)
- Transaction history does not display internal transactions (channel events)
- No keysend message display
- No closing transaction id for closed channels < 100 confirmations
- No legacy Segwit addresses (P2PSH)
- No Taproot addresses (only for versions prior to 24.05)
- No live updates of views (refresh manually)
- No absolute on-chain fee calculation 
- No watchtower management

**On the other hand Core Lightning supports the following features that are not supported on LND:**
- Bolt12 sending
- Bolt12 receiving