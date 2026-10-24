# Architecture — Elyne Mobile

[Français](architecture.md) · [Overview](../README.en.md)

## Simplified flow

Voice/text/image input → Android orchestration → local model and authorized tools → continuous memory → answer or approved action.

## Components and boundaries

- The Android application separates identity, conversation engine, continuity, tools, and journal into distinct components.
- The website advertises a quantized multimodal GGUF model and a native C++/NDK arm64 runtime. NPU acceleration and cache optimizations are version- and hardware-dependent goals.
- Android permissions, message access, and encrypted memory need verification on each distributed build and target device.

This textual flow describes the product architecture. It does not replace verification on a specific build, hardware profile, and configuration. The [evidence summary](evidence.en.md) states what is actually documented.
