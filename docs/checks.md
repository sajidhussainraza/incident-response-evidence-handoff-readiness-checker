# Checks

## No chain-of-custody forms

Key `chain_of_custody_forms`, severity critical, weight 20. Undocumented custody makes evidence contestable. Fix: Use signed custody forms for every transfer.

## Hashes not verified on transfer

Key `hashes_verified_on_transfer`, severity critical, weight 18. Corruption or tampering goes unnoticed without hashes. Fix: Hash before sending and verify on receipt.

## Transfer channel not secure

Key `secure_transfer_channel`, severity high, weight 14. Evidence in plain email leaks victim data twice. Fix: Transfer via encrypted, access-controlled channels.

## No recipient acknowledgement

Key `recipient_acknowledgement`, severity high, weight 12. Sent is not received; gaps surface in court. Fix: Require written acknowledgement with hash list.

## Evidence inventory incomplete

Key `evidence_inventory_complete`, severity high, weight 12. Missing items are discovered by the other side. Fix: Maintain a complete, numbered evidence inventory.

## Retention schedule undefined

Key `retention_schedule_defined`, severity medium, weight 10. Early deletion and endless keeping both create risk. Fix: Define retention and destruction schedules.

## Privilege review not done

Key `privilege_review_done`, severity medium, weight 8. Handoffs can waive legal privilege by accident. Fix: Review for privilege before external handoff.

## Handoff never drilled

Key `handoff_drilled`, severity low, weight 6. First real handoff should not be the first attempt. Fix: Drill evidence handoff twice a year.
