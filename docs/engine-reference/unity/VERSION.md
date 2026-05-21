# Unity Engine — Version Reference

| Field | Value |
|-------|-------|
| **Engine Version** | Unity 6.4 (6000.4) |
| **Release Date** | 2026 |
| **Project Pinned** | 2026-05-20 |
| **Last Docs Verified** | 2026-05-20 |
| **LLM Knowledge Cutoff** | May 2025 |

## Knowledge Gap Warning

The LLM's training data likely covers Unity up to ~2022 LTS (2022.3). The entire
Unity 6 release series (formerly Unity 2023 Tech Stream) introduced significant
changes that the model does NOT know about. Always cross-reference this directory
before suggesting Unity API calls.

## Post-Cutoff Version Timeline

| Version | Release | Risk Level | Key Theme |
|---------|---------|------------|-----------|
| 6.0 | Oct 2024 | HIGH | FindObjectsByType, UI Toolkit event overhaul, Enlighten removed, light probe brightness change |
| 6.1 | Nov 2024 | MEDIUM | _CLUSTER_LIGHT_LOOP keyword replaces _FORWARD_PLUS, DirectX 12 default on Windows |
| 6.2 | Dec 2024 | HIGH | URP render graph required, SetupRenderPasses deprecated, VisualElement.transform removed |
| 6.3 LTS | Dec 2025 | HIGH | First LTS since 6.0, production-ready DOTS, enhanced 2D/URP features |
| 6.4 | 2026 | HIGH | URP Compatibility Mode fully removed, PVRTC removed, runtime SpriteAtlas, EntityId type |

## Major Changes from 2022 LTS to Unity 6.3 LTS

### Breaking Changes
- **Entities/DOTS**: Major API overhaul in Entities 1.0+, complete redesign of ECS patterns
- **Input System**: Legacy Input Manager deprecated, new Input System is default
- **Rendering**: URP/HDRP significant upgrades, SRP Batcher improvements
- **Addressables**: Asset management workflow changes
- **Scripting**: C# 9 support, new API patterns

### New Features (Post-Cutoff)
- **DOTS**: Production-ready Entity Component System (Entities 1.3+)
- **Graphics**: Enhanced URP/HDRP pipelines, GPU Resident Drawer
- **Multiplayer**: Netcode for GameObjects improvements
- **UI Toolkit**: Production-ready for runtime UI (replaces UGUI for new projects)
- **Async Asset Loading**: Improved Addressables performance
- **Web**: WebGPU support

### Deprecated Systems
- **Legacy Input Manager**: Use new Input System package
- **Legacy Particle System**: Use Visual Effect Graph
- **UGUI**: Still supported, but UI Toolkit recommended for new projects
- **Old ECS (GameObjectEntity)**: Replaced by modern DOTS/Entities

## Verified Sources

- Official docs: https://docs.unity3d.com/6000.4/Documentation/Manual/index.html
- Unity 6 releases: https://unity.com/releases/unity-6/support
- Unity 6.0 upgrade guide: https://docs.unity3d.com/6000.1/Documentation/Manual/UpgradeGuideUnity6.html
- Unity 6.1 upgrade guide: https://docs.unity3d.com/6000.1/Documentation/Manual/UpgradeGuideUnity61.html
- Unity 6.2 upgrade guide: https://docs.unity3d.com/6000.2/Documentation/Manual/UpgradeGuideUnity62.html
- Unity 6.4 what's new: https://docs.unity3d.com/6000.4/Documentation/Manual/WhatsNewUnity64.html
- C# API reference: https://docs.unity3d.com/6000.4/Documentation/ScriptReference/index.html
