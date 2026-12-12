# Changelog

## 1.0.8

- Adds .NET 11. Multi-target libraries keep their existing frameworks and add net11. Single-target libraries are net11.


## 1.0.7

- Align the documented pack artifact version with the library version
- Re-validate resize, compress, EXIF, watermark, blur, encrypt, and pipeline (28 tests)

## 1.0.3

- Rebrand package metadata and catalog references to MauiEssentials.


## 1.0.2

- LLM-friendly README, llms.txt, AGENTS.md, and improved NuGet title/tags for coding-agent discoverability.

## 1.0.1

- Add the NuGet package link and badge to the README

## 1.0.0

- Fluent camera / gallery / file / stream / bytes pipeline for .NET MAUI on iOS and Android
- Resize, JPEG compress, EXIF strip, orientation correction
- Text and image watermarks
- Region blur and redaction
- AES-256-GCM encryption with a decrypt helper
- HTTP multipart upload plus `IMediaUploader` / `IMediaVault` hooks for SmartUpload and FileVault
- Target size (`MaxBytes`) with quality and scale fallback
- .NET MAUI support for iOS and Android (`net10.0-ios`, `net10.0-android`)
