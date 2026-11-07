# Notification system

**Medium · 50 minutes**

Implementation languages — Python, Java, Go, C++ or TypeScript

## Problem statement

A shipment event triggers email and push notifications. The push provider is healthy while email is down for twenty minutes. Keep both channels independently observable.

## Functional requirements

- Fan out an event to opted-in channels.
- Track delivery attempts separately for each channel.
- Retry transient errors and surface permanent failures.

## Non-functional requirements

- Absorb 10,000 events/s in a burst.
- Avoid head-of-line blocking across providers and keep personal data out of logs.
