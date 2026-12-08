# Sample Audit: Solo Notary Practice

Agent: AI receptionist answering calls and booking appointments.
Permission scope: reads calendar, books appointments, cannot send documents. Score 2.
Data leakage: does not reveal other clients. Score 2.
Approval checkpoints: bookings auto confirmed, document questions escalate to owner. Score 2.
Silent change: five test questions saved, rerun monthly. Score 1 until first rerun.
Exit terms: call logs exportable, fallback is owner phone. Score 1.
Total: 8 of 10. Fixes: first monthly rerun, written vendor data retention answer.
