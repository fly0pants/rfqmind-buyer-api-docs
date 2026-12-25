Buyer API & AI-Agent Sourcing Skill
===================================

The `RFQMind Developer API <https://rfqmind.com/developers>`_ lets AI agents and procurement systems search the industrial catalog, prepare quote-ready RFQs, track quotations, and contact suppliers on behalf of a buyer account while keeping human approval in the loop.

Quick Start
-----------

1. Create or sign in to a buyer account via `RFQMind Buyer Workspace <https://rfqmind.com/>`_.
2. Open **Buyer workspace → Developer API**, choose permissions, and copy the key once.
3. Install the sourcing skill ``@fly0pants/rfqmind-buyer-sourcing`` (requires Node.js 18+):

.. code-block:: bash

   # OpenClaw
   openclaw skills install @fly0pants/rfqmind-buyer-sourcing

   # Claude Code
   npx -y clawhub --workdir ~/.claude install @fly0pants/rfqmind-buyer-sourcing

   # Codex
   npx -y clawhub --workdir ~/.codex install @fly0pants/rfqmind-buyer-sourcing

4. Provide your key via environment variable (never commit keys or paste them into chat):

.. code-block:: bash

   export RFQMIND_BUYER_API_KEY='rfqb_live_...'
   curl -H "Authorization: Bearer $RFQMIND_BUYER_API_KEY" \
     "https://rfqmind.com/api/v1/buyer/products?q=mini%20excavator&limit=5"

Rate Limits by Verification Tier
--------------------------------

Daily limits reset at 00:00 UTC and apply per buyer account across all active keys:

- **Unverified**: 1 active key (30 days), 20 req/min, 300 reads/day, 1 RFQ submission/day, product inquiries unavailable.
- **Verified email & company profile**: 3 active keys (90 days), 60 req/min, 3,000 reads/day, 5 RFQ submissions/day, 10 product inquiries/day.
- **Enterprise verified**: 5 active keys (180 days), 120 req/min, 20,000 reads/day, 30 RFQ submissions/day, 50 product inquiries/day.

Built-in Safeguards
-------------------

- Every RFQ enters marketplace review before suppliers see it.
- Buyer contact details always come from the authenticated account.
- Drafts created in the `AI RFQ Builder <https://rfqmind.com/rfq>`_ stay private; AI never sets pricing or commitments.
- The sourcing skill asks for confirmation before any submission or supplier message.

Also see: `RFQMind Trust Center <https://rfqmind.com/trust>`_, `Industrial Categories <https://rfqmind.com/categories>`_, `Supplier Onboarding <https://rfqmind.com/supplier-apply>`_.
