# 🏍️ Rider Companion for Electric ATVs *(working title)*

[← Back to profile](../README.md)

> 🔒 **In development, details under wraps.** This page describes what the rider gets. How it works is not published.

**Your electric ATV in your pocket, without a phone app.**

A small device the rider carries, which adds features the vehicle doesn't have out of the box.

## What the rider gets

- **🔒 Guest mode, one press.** Lending the vehicle to a less experienced rider? One action caps the vehicle's speed, and only the owner can undo it.
- **🔋 "How far can I still go?"** A remaining-range estimate based on *your* riding and the battery's actual condition, not a generic factory number.
- **🔊 Alerts you hear, not a screen you read.** The device speaks up in Hebrew only when something matters: a battery problem, overheating, or a fault.
- **⚖️ Battery care** with one press.

## Designed around safety

Anything that touches the vehicle's behavior follows strict rules: it can only make the vehicle **safer, never faster**, everything is reversible, and it acts only while the vehicle is standing still.

## Status

Core logic built and covered by automated tests, with first checks done on a real vehicle. Field testing is next.

**Stack:** ESP32-S3 · C++ / PlatformIO · on-device Hebrew voice
