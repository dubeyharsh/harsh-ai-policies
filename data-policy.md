# Harsh AI Data Policy

**Effective date:** November 27, 2026

Harsh AI is an experimental inference provider operated by Harsh Dubey. This policy describes the handling of prompts and outputs for the prototype model endpoint submitted for provider review.

## What we process

Requests may include prompts, conversation history, generation parameters, and model outputs. We also process limited technical metadata needed to operate and troubleshoot the service, such as timestamps, request status, latency, token counts, IP address, and infrastructure logs.

## Retention and training

The operator does not intentionally retain prompts or model outputs after request processing and does not use them to train models. Transient processing may occur in memory and in provider or infrastructure logs outside the operator's direct control.

RunPod may process technical metadata under its own policies and terms. Users should not submit confidential, regulated, or sensitive information to this experimental endpoint.

## Sharing and subprocessors

The endpoint runs on rented RunPod GPU capacity. RunPod is the infrastructure subprocessor for hosting and network delivery. We do not sell prompt or output data.

## Security and changes

This is a single-replica research prototype, not a production security service. We may change or suspend the endpoint while testing. Material policy changes will be reflected on this page.

## Contact

For questions about this policy, contact the operator through the work email associated with the provider application.

This prototype policy is informational and is not legal advice.
