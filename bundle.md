---
bundle:
  name: contacts
  version: 0.1.0
  description: |
    Cross-app contact management — gather fragments from iMessage, Teams, and Google,
    assemble unified contact records, confirm with user, write to Apple Contacts
    with Google Contacts sync.

includes:
  - bundle: git+https://github.com/microsoft/amplifier-foundation@main
  - bundle: contacts:behaviors/contact-intelligence
---

# Contact Intelligence

@contacts:context/contacts-knowledge.md

---

@foundation:context/shared/common-system-base.md
