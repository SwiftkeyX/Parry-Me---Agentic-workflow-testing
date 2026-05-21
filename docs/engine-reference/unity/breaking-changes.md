# Unity 6.4 — Breaking Changes

**Last verified:** 2026-05-20 (upgraded from 6.3 LTS docs, 2026-02-13)

This document tracks breaking API changes and behavioral differences between Unity 2022 LTS
(likely in model training) and Unity 6.3 LTS (current version). Organized by risk level.

## HIGH RISK — Will Break Existing Code

### Entities/DOTS API Complete Overhaul
**Versions:** Entities 1.0+ (Unity 6.0+)

```csharp
// ❌ OLD (pre-Unity 6, GameObjectEntity pattern)
public class HealthComponent : ComponentData {
    public float Value;
}

// ✅ NEW (Unity 6+, IComponentData)
public struct HealthComponent : IComponentData {
    public float Value;
}

// ❌ OLD: ComponentSystem
public class DamageSystem : ComponentSystem { }

// ✅ NEW: ISystem (unmanaged, Burst-compatible)
public partial struct DamageSystem : ISystem {
    public void OnCreate(ref SystemState state) { }
    public void OnUpdate(ref SystemState state) { }
}
```

**Migration:** Follow Unity's ECS migration guide. Major architectural changes required.

---

### Input System — Legacy Input Deprecated
**Versions:** Unity 6.0+

```csharp
// ❌ OLD: Input class (deprecated)
if (Input.GetKeyDown(KeyCode.Space)) { }

// ✅ NEW: Input System package
using UnityEngine.InputSystem;
if (Keyboard.current.spaceKey.wasPressedThisFrame) { }
```

**Migration:** Install Input System package, replace all `Input.*` calls with new API.

---

### URP/HDRP Renderer Feature API Changes
**Versions:** Unity 6.0+

```csharp
// ❌ OLD: ScriptableRenderPass.Execute signature
public override void Execute(ScriptableRenderContext context, ref RenderingData data)

// ✅ NEW: Uses RenderGraph API
public override void RecordRenderGraph(RenderGraph renderGraph, ContextContainer frameData)
```

**Migration:** Update custom render passes to use RenderGraph API.

---

## MEDIUM RISK — Behavioral Changes

### Addressables — Asset Loading Returns
**Versions:** Unity 6.2+

Asset loading failures now throw exceptions by default instead of returning null.
Add proper exception handling or use `TryLoad` variants.

```csharp
// ❌ OLD: Silent null on failure
var handle = Addressables.LoadAssetAsync<Sprite>("key");
var sprite = handle.Result; // null if failed

// ✅ NEW: Throws on failure, use try/catch or TryLoad
try {
    var handle = Addressables.LoadAssetAsync<Sprite>("key");
    var sprite = await handle.Task;
} catch (Exception e) {
    Debug.LogError($"Failed to load: {e}");
}
```

---

### Physics — Default Solver Iterations Changed
**Versions:** Unity 6.0+

Default solver iterations increased for better stability.
Check `Physics.defaultSolverIterations` if you rely on old behavior.

---

## LOW RISK — Deprecations (Still Functional)

### UGUI (Legacy UI)
**Status:** Deprecated but supported
**Replacement:** UI Toolkit

UGUI still works but UI Toolkit is recommended for new projects.

---

### Legacy Particle System
**Status:** Deprecated
**Replacement:** Visual Effect Graph (VFX Graph)

---

### Old Animation System
**Status:** Deprecated
**Replacement:** Animator Controller (Mecanim)

---

## Platform-Specific Breaking Changes

### WebGL
- **Unity 6.0+**: WebGPU is now the default (WebGL 2.0 fallback available)
- Update shaders for WebGPU compatibility

### Android
- **Unity 6.0+**: Minimum API level raised to 24 (Android 7.0)

### iOS
- **Unity 6.0+**: Minimum deployment target raised to iOS 13

---

## Migration Checklist

When upgrading from 2022 LTS to Unity 6.3 LTS:

- [ ] Audit all DOTS/ECS code (complete rewrite likely needed)
- [ ] Replace `Input` class with Input System package
- [ ] Update custom render passes to RenderGraph API
- [ ] Add exception handling to Addressables calls
- [ ] Test physics behavior (solver iterations changed)
- [ ] Consider migrating UGUI to UI Toolkit for new UI
- [ ] Update WebGL shaders for WebGPU
- [ ] Verify minimum platform versions (Android/iOS)

---

---

## Version-Specific Changes (6.0 → 6.4, fetched from official upgrade guides)

### Unity 6.0 — Object Find API Renamed

```csharp
// ❌ OLD — compile warning in 6.0+
Object.FindObjectsOfType<Enemy>()
Object.FindObjectOfType<Player>()

// ✅ NEW — required parameter
Object.FindObjectsByType<Enemy>(FindObjectsSortMode.None)
Object.FindFirstObjectByType<Player>()
Object.FindAnyObjectByType<Player>()  // faster, no order guarantee
```

### Unity 6.0 — GraphicsFormat Enums Removed (compile error)

```csharp
// ❌ These produce compile errors in 6.0+
GraphicsFormat.DepthAuto
GraphicsFormat.ShadowAuto
GraphicsFormat.VideoAuto
// ✅ Use explicit depth/shadow formats instead
```

### Unity 6.0 — UI Toolkit Event API

```csharp
// ❌ OLD
protected override void ExecuteDefaultAction(EventBase evt) { }
protected override void ExecuteDefaultActionAtTarget(EventBase evt) { }
evt.PreventDefault();

// ✅ NEW
protected override void HandleEventTrickleDown(EventBase evt) { }
protected override void HandleEventBubbleUp(EventBase evt) { }
evt.StopPropagation();
```

### Unity 6.0 — Light Probe Brightness Change (visual, not compile)

Light probes are now rendered at 100% brightness (was 94%). Objects using light
probes will appear slightly brighter after upgrading. Adjust lighting if needed.

### Unity 6.0 — Enlighten Baked GI Removed

Enlighten is fully removed. Unity automatically substitutes Progressive Lightmapper.
`Lightmapping.Bake()` / `Lightmapping.BakeAsync()` replace the removed "Auto Generate" toggle.

### Unity 6.1 — Shader Keyword Renamed

```hlsl
// ❌ OLD — custom shaders using this will silently not apply forward+ lighting
#if defined(_FORWARD_PLUS)

// ✅ NEW
#if defined(_CLUSTER_LIGHT_LOOP)
```

### Unity 6.1 — Windows Graphics API Default Changed

Windows projects now default to **DirectX 12** (not DirectX 11).
If your project has custom DX11-specific code, test on DX12.
Legacy projects retain their previous explicit API selection.

### Unity 6.2 — URP AfterRendering Injection Point

```csharp
// ❌ AfterRendering now fires AFTER the final blit (changed behavior)
// If your pass relied on running before FXAA/upscalers:

// ✅ Use AfterRenderingPostProcessing instead to preserve old behavior
renderPassEvent = RenderPassEvent.AfterRenderingPostProcessing;
```

### Unity 6.2 — URP SetupRenderPasses Deprecated

```csharp
// ❌ DEPRECATED — will be removed in a future version
public override void SetupRenderPasses(ScriptableRenderer renderer, in RenderingData data) { }

// ✅ NEW — use render graph in AddRenderPasses
public override void AddRenderPasses(ScriptableRenderer renderer, ref RenderingData data) {
    renderer.EnqueuePass(renderPass);
}
public override void RecordRenderGraph(RenderGraph renderGraph, ContextContainer frameData) {
    // render graph API
}
```

### Unity 6.2 — VisualElement.transform Deprecated

```csharp
// ❌ DEPRECATED
element.transform.position = new Vector2(100, 0);
element.transform.rotation = Quaternion.Euler(0, 0, 45);
element.transform.scale = new Vector3(2, 2, 1);

// ✅ NEW
element.style.translate = new StyleTranslate(new Translate(100, 0));
element.style.rotate = new StyleRotate(new Rotate(45));
element.style.scale = new StyleScale(new Scale(new Vector2(2, 2)));

// Read values back via resolvedStyle
var pos = element.resolvedStyle.translate;
```

### Unity 6.4 — URP Compatibility Mode FULLY REMOVED

The `URP_COMPATIBILITY_MODE` scripting symbol no longer exists.
Any Scriptable Renderer Feature using the old compatibility path WILL BREAK.
All custom render passes must use the Render Graph API (see `RecordRenderGraph`).

### Unity 6.4 — PVRTC Texture Format Removed

PowerVR compression can no longer be targeted during texture import.
Replace all PVRTC-compressed textures with **ASTC** (recommended) or **ETC2**.

---

**Sources:**
- https://docs.unity3d.com/6000.1/Documentation/Manual/UpgradeGuideUnity6.html
- https://docs.unity3d.com/6000.1/Documentation/Manual/UpgradeGuideUnity61.html
- https://docs.unity3d.com/6000.2/Documentation/Manual/UpgradeGuideUnity62.html
- https://docs.unity3d.com/6000.4/Documentation/Manual/WhatsNewUnity64.html
- https://docs.unity3d.com/Packages/com.unity.entities@1.3/manual/upgrade-guide.html
