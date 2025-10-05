# C3SDKV2Guide
# CONSTRUCT 3 SDK v2 - COMPREHENSIVE GUIDE AND MANUAL
# ===============================================================

This guide contains all critical points, pitfalls and solutions encountered while 
developing addons with Construct 3 SDK v2. Prepared based on real project experiences.

## 📋 1. IDENTIFIERS & VERSIONING
=================================

### ID Consistency (VITAL IMPORTANCE)
- addon.json → "id": "myAddonID" 
- behavior.js → const BEHAVIOR_ID = "myAddonID"
- c3runtime/main.js → C3.Behaviors.myAddonID.*
- lang/en-US.json → behaviors.myaddonid.* (lowercase!)
- ❗ EVEN ONE CHARACTER DIFFERENCE CAUSES "RUNTIME MISSING" ERROR!

### Version Management
- Version MUST be incremented with every package release
- C3 may silently ignore the same version
- Format: "major.minor.patch.build" (e.g: "2.1.0.5")
- Increment build for every attempt (for cache bypass)
- Always backup working versions!
- If minimum C3 version required: "min-construct-version": "449"

### Identity Stability
- id is fixed and unique: choose once, never change
- ID change after publication = project incompatibility
- ID naming convention: "companyName_addonName" (snake_case)

## 📁 2. FILE STRUCTURE & PACKAGE MANAGEMENT
===========================================

### file-list Accuracy (ULTRA CRITICAL)
```json
"file-list": [
  "aces.json",
  "behavior.js",
  "icon.svg",
  "lang/en-US.json",
  "c3runtime/main.js"
]
```
- Case-sensitive! en-US.json ≠ en-us.json ≠ EN-US.json
- Use forward slash: c3runtime/main.js (NOT \!)
- Missing file = instant crash
- File names in ZIP must match file-list exactly

### Package Internal Structure
- Root: addon.json, aces.json, behavior.js, icon.svg
- Subfolders: c3runtime/, lang/
- Forward slash path guarantee in ZIP archive
- Windows backslash problem is common error source

## 🌐 3. LANGUAGE (i18n) & ACE SCHEMA
====================================

### Language Tree Structure
```json
{
  "text": {
    "behaviors": {
      "myaddonid": {  // addon.json.id.toLowerCase()
        "name": "My Addon",
        "description": "Description",
        "aceCategories": {
          "general": "General"
        },
        "conditions": {
          "my-condition": {
            "name": "Name",
            "desc": "Description",
            "list-name": "List Name",
            "display-text": "Display text"
          }
        },
        "actions": { /* same format */ },
        "expressions": { /* same format */ }
      }
    }
  }
}
```

### ACE Category Requirement
- Every Condition/Action/Expression must have category
- Must have corresponding entry in aceCategories dictionary
- Missing category = "category language string missing" error

### ACE Identity Rules
- id fields must be unique (avoid case-insensitive conflicts)
- Condition: isTrigger (true/false) properly set
- Action parameters: types (number, string, combo) clear
- Expression: returnType (number/string/any) mandatory
- Missing name/desc causes editor/compilation crash

## 🏗️ 4. RUNTIME SCRIPTS (SDK v2)
==================================

### Script Type Selection (AVOID CONFUSION)
```javascript
// CLASSIC SCRIPT (Recommended - Simple)
this._info.SetC3RuntimeScripts(["c3runtime/main.js"]);
// Do not use export in runtime file

// ES MODULE (Advanced)
this._info.SetRuntimeModuleMainScript("c3runtime/main.js");
// main.js must be module compatible (can use export)
```
- ❌ DO NOT USE BOTH TOGETHER!
- ❌ Do not mix module + classic

### Class Hierarchy (SDK v2)
```javascript
// Correct structure for Behavior
C3.Behaviors.myAddonID = class myAddonName extends globalThis.ISDKBehaviorBase {
  constructor() { super(); }
};

C3.Behaviors.myAddonID.Type = class myAddonNameType extends globalThis.ISDKBehaviorTypeBase {
  constructor(sdkPlugin, iObjectType) { super(sdkPlugin, iObjectType); }
};

C3.Behaviors.myAddonID.Instance = class myAddonNameInstance extends globalThis.ISDKBehaviorInstanceBase {
  constructor(inst) { 
    super(inst);
    // Basic assignments here
    // NO WorldInfo ACCESS!
  }
  
  OnCreate() {
    // WorldInfo safe here
    this.wi = this._inst.GetWorldInfo();
    // Heavy operations here
  }
  
  Tick() {
    // Runs every frame
  }
  
  Release() {
    super.Release();
    // Cleanup operations
  }
};
```

### Method Lifecycle (VITAL)
1. **constructor(inst)**: Basic variable assignments, NO WorldInfo!
2. **OnCreate()**: WorldInfo access, heavy initializations
3. **Tick()**: Per-frame logic
4. **Release()**: Cleanup operations

## 🚫 5. PITFALLS TO AVOID
========================

### GlobalThis Usage (SDK v1 Legacy)
```javascript
// ❌ WRONG (SDK v1 style)
globalThis.myFunction = function() {}
globalThis.myVariable = 5;

// ✅ CORRECT (SDK v2 module style)
const myFunction = function() {}
let myVariable = 5;
```

### WorldInfo Timing Error
```javascript
// ❌ WRONG - in constructor
constructor(inst) {
  super(inst);
  this.wi = this._inst.GetWorldInfo(); // UNDEFINED ERROR!
}

// ✅ CORRECT - in OnCreate  
OnCreate() {
  this.wi = this._inst.GetWorldInfo(); // SAFE
}
```

### aceCategories Hell
- Problem: C3 category system overly sensitive
- Temporary solution: Bypass with empty aces.json {}
- Permanent solution: Copy example from working project
- Missing category = instant crash

### Cache Trap (VERY COMMON)
- C3 Service Worker holds aggressive cache
- Each change: Uninstall → Clear Cache → Reinstall
- Settings → Clear cache + Ctrl+F5
- Clear browser Site data/Service worker
- Version number must be incremented

### Deprecated Method Usage
- ❌ SetSupportedRuntimes(): Ineffective in SDK v2, shows warning
- ❌ this._startTicking(): Not available in SDK v2
- ❌ Old SDK v1 event systems

## ⚙️ 6. PROPERTIES & EDITOR SETTINGS
====================================

### SetProperties Order
```javascript
// 1. First runtime script declaration
this._info.SetC3RuntimeScripts(["c3runtime/main.js"]);
// 2. Then properties
this._info.SetProperties([...]);
```

### Property Types
- number/string/bool/combo properly defined
- combo options must have correspondence in lang file
- initialValues at reasonable values
- Property validation client-side

### Editor Metadata
- name, description, help-url present in language
- For proper appearance in Addon Manager
- icon.svg reasonable size (32x32 or 64x64)

## 🎯 7. PERFORMANCE & LOOPS
===========================

### Tick Optimization
- Do not perform heavy calculations every frame
- Pre-calculate easing tables
- Avoid unnecessary memory allocation
- Reuse local objects when possible

### Event Triggering
- Be careful with On start, On end triggers
- Risk of re-entrancy/infinite loops
- Keep trigger calls to minimum

### Memory Management
- Reduce GC pressure
- Do not write large arrays/objects to globalThis
- Keep clean using namespace

## 💾 8. SAVE/LOAD & SERIALIZATION
=================================

### State Consistency
- Explicitly serialize tween intermediate states (progress, target, start)
- Implement SaveToJSON/LoadFromJSON
- Include private variables in state

### Backward Compatibility
- Ensure compatibility with old saves when adding fields
- Keep version field in state
- Implement graceful degradation

## 🔧 9. TEST & DIAGNOSIS STRATEGIES
===================================

### Debug Approach
1. **First**: Run runtime with empty aces.json {}
2. **Then**: Add properties and test
3. **Last**: Carefully add ACEs

### Development Workflow
- Fast iteration with developer mode
- "Install unpacked" folder test
- See line numbers in console
- Final test with .c3addon package

### Console Logging
- Initial integration: log critical stages
- constructor, OnCreate, runtime bind
- Remove logs in production

### Cache Clearing Ritual
```
1. Addon Manager → Uninstall
2. Settings → Clear cache  
3. Ctrl+F5 refresh page
4. Browser → Site settings → Clear data
5. Clear service worker
6. Install new addon
```

## 🚨 10. RED ALERT ERRORS & SOLUTIONS
=====================================

### "missing addon 'X' plugin runtime file"
- **Cause**: ID mismatch
- **Solution**: addon.json.id = BEHAVIOR_ID = runtime class names

### "category language string missing for 'conditions'"
- **Cause**: aceCategories missing  
- **Solution**: Empty aces.json {} or proper category definition

### "Cannot read properties of undefined (reading 'GetOpacity')"
- **Cause**: WorldInfo timing error
- **Solution**: Move GetWorldInfo() call to OnCreate()

### "this._startTicking is not a function"
- **Cause**: SDK v1 legacy
- **Solution**: Remove _startTicking() calls, Tick() method sufficient

### "globalThis is not defined"
- **Cause**: Module/classic script confusion
- **Solution**: Declare script type through single method

## 📋 11. PRE-RELEASE FINAL CHECKLIST
====================================

### Package Structure Check
- [ ] All required files present at root
- [ ] file-list matches real files exactly (case-sensitive)
- [ ] Forward slash paths in ZIP
- [ ] No unnecessary files (backup, .git, node_modules)

### Identity Check  
- [ ] addon.json.id = BEHAVIOR_ID/PLUGIN_ID
- [ ] Runtime class names consistent
- [ ] id.toLowerCase() used in lang file

### Language Check
- [ ] aceCategories + all ACE name/desc keys present
- [ ] category field present in each ACE item
- [ ] No Turkish character issues
- [ ] HTML/markup not excessive

### Runtime Check
- [ ] Classic (SetC3RuntimeScripts) OR module (SetRuntimeModuleMainScript)
- [ ] Constructor: constructor(inst), super(inst)
- [ ] Heavy operations in OnCreate()
- [ ] WorldInfo access after OnCreate()

### Cleanup Check
- [ ] No deprecated calls (SetSupportedRuntimes etc.)
- [ ] No globalThis pollution  
- [ ] Console logs removed in production
- [ ] No unnecessary dependencies

### Version & Cache
- [ ] Version higher than previous build
- [ ] Cache clearing steps applied
- [ ] Tested in different browsers

### Functional Test
- [ ] Behavior/plugin adds and works in demo project
- [ ] Properties appear correctly and work
- [ ] ACEs appear in Event Sheet (if any)
- [ ] Save/Load operation works correctly
- [ ] Performance at acceptable level

## 🛠️ 12. GUARANTEED WORKING TEMPLATES
=====================================

### Minimal Working Behavior Template
```javascript
// addon.json
{
  "type": "behavior",
  "sdk-version": 2,
  "id": "myBehavior",
  "name": "My Behavior", 
  "version": "1.0.0.0",
  "author": "Your Name",
  "editor-scripts": ["behavior.js"],
  "file-list": [
    "aces.json", 
    "behavior.js", 
    "icon.svg", 
    "lang/en-US.json", 
    "c3runtime/main.js"
  ]
}

// behavior.js
"use strict";
{
  const BEHAVIOR_ID = "myBehavior";
  const BEHAVIOR_CLASS = SDK.Behaviors.myBehavior = class myBehavior extends SDK.IBehaviorBase {
    constructor() {
      super(BEHAVIOR_ID);
      SDK.Lang.PushContext("behaviors." + BEHAVIOR_ID.toLowerCase());
      this._info.SetName(lang(".name"));
      this._info.SetDescription(lang(".description"));
      this._info.SetC3RuntimeScripts(["c3runtime/main.js"]);
      this._info.SetProperties([
        new SDK.PluginProperty("float", "speed", 100)
      ]);
      SDK.Lang.PopContext();
    }
  };
  BEHAVIOR_CLASS.Register(BEHAVIOR_ID, BEHAVIOR_CLASS);
}

// c3runtime/main.js
"use strict";
C3.Behaviors.myBehavior = class myBehavior extends globalThis.ISDKBehaviorBase {
  constructor() { super(); }
};

C3.Behaviors.myBehavior.Type = class myBehaviorType extends globalThis.ISDKBehaviorTypeBase {
  constructor(sdkPlugin, iObjectType) { super(sdkPlugin, iObjectType); }
};

C3.Behaviors.myBehavior.Instance = class myBehaviorInstance extends globalThis.ISDKBehaviorInstanceBase {
  constructor(inst) { 
    super(inst);
    const props = this._getInitProperties();
    if (props) {
      this.speed = props[0];
    }
  }
  
  OnCreate() { 
    this.wi = this._inst.GetWorldInfo(); 
  }
  
  Tick() { 
    // Game logic here
  }
  
  Release() { 
    super.Release(); 
  }
};

// aces.json (safe start)
{}

// lang/en-US.json
{
  "languageTag": "en-US",
  "fileDescription": "Strings for my behavior",
  "text": {
    "behaviors": {
      "mybehavior": {
        "name": "My Behavior",
        "description": "Does something useful"
      }
    }
  }
}
```

## 🎯 13. PRO TIPS & ADVANCED TECHNIQUES
=======================================

### Version Strategy
- Major: Breaking changes
- Minor: New features
- Patch: Bug fixes  
- Build: Development iterations

### Multi-language Support
- Separate .json for each language (en-US.json, tr-TR.json)
- Fallback mechanism (en-US default)
- Extra attention for right-to-left languages

### Performance Profiling
- Measure Tick() performance with Chrome DevTools
- Take heap snapshot for memory leaks
- Target 60 FPS, don't drop below 30 FPS

### Advanced ACE Patterns
- Parameter validation at runtime
- Dynamic combo items
- Expression chaining support
- Custom parameter types

## 🔍 14. COMMON MISCONCEPTIONS
==============================

### "SDK v2 is backward compatible"
- ❌ Wrong: Many v1 APIs are deprecated/removed
- ✅ Correct: Write from scratch with v2 syntax

### "File-list is optional"
- ❌ Wrong: Missing file list = runtime crash
- ✅ Correct: Every file must be listed

### "Cache clears automatically"
- ❌ Wrong: Service Worker aggressive cache
- ✅ Correct: Manual cache clearing required

### "Changing ID is harmless"
- ❌ Wrong: Existing projects may break  
- ✅ Correct: ID should stay constant, only increment version

## 📚 15. ADDITIONAL RESOURCES & REFERENCES
==========================================

### Official Documentation
- Construct 3 Addon SDK Guide
- Runtime Scripts in SDK v2
- ACE Schema Documentation  
- TypeScript Support Guide

### Official Links
- https://www.construct.net/en/make-games/manuals/addon-sdk
- https://www.construct.net/en/make-games/manuals/addon-sdk/guide/c3addon-file
- https://www.construct.net/en/make-games/manuals/addon-sdk/guide/runtime-scripts/sdk-v2

### Community Resources
- Scirra Forum SDK Section
- GitHub Construct Addon Examples
- Discord Developer Channels

### Debugging Tools
- Chrome DevTools (Console, Network, Memory)
- VS Code Extensions (JSON Schema validation)
- Construct 3 Developer Console

## 🎯 16. SUMMARY: 10 MOST CRITICAL RULES
=========================================

1. **ID Consistency**: Use same ID everywhere
2. **file-list Accuracy**: Case-sensitive, full path
3. **WorldInfo Timing**: Access in OnCreate()  
4. **Script Type Selection**: Classic OR module, not mixed
5. **Version Increment**: Mandatory in every build
6. **Cache Clearing**: Pre-test ritual
7. **aceCategories**: Bypass with empty aces.json
8. **Constructor Simplicity**: Heavy operations in OnCreate()
9. **Avoid Deprecated**: Don't use SDK v1 remnants
10. **Test Strategy**: Gradual complexity increase

## 🔄 17. ADDON TYPE DIFFERENCES: EFFECT, PLUGIN, THEME
======================================================

### 🎨 EFFECT ADDONS
**Main Differences from Behavior:**

#### addon.json Changes:
```json
{
  "type": "effect",
  "editor-scripts": ["effect.js"],  // NOT behavior.js
  "file-list": [
    "aces.json", 
    "effect.js",              // Main script name
    "icon.svg", 
    "lang/en-US.json", 
    "c3runtime/main.js"
  ]
}
```

#### effect.js Structure:
```javascript
const EFFECT_ID = "myEffect";
const EFFECT_CLASS = SDK.Effects.myEffect = class myEffect extends SDK.IEffectBase {
  constructor() {
    super(EFFECT_ID);
    this._info.SetName(lang(".name"));
    this._info.SetDescription(lang(".description"));
    this._info.SetC3RuntimeScripts(["c3runtime/main.js"]);
    // Effect-specific properties
    this._info.SetProperties([
      new SDK.PluginProperty("float", "intensity", 1.0),
      new SDK.PluginProperty("color", "tint", [1, 1, 1])
    ]);
  }
};
```

#### c3runtime/main.js for Effects:
```javascript
C3.Effects.myEffect = class myEffect extends globalThis.ISDKEffectBase {
  constructor() { super(); }
};

C3.Effects.myEffect.Type = class myEffectType extends globalThis.ISDKEffectTypeBase {
  constructor(sdkPlugin) { super(sdkPlugin); }
};

C3.Effects.myEffect.Instance = class myEffectInstance extends globalThis.ISDKEffectInstanceBase {
  constructor(inst) { 
    super(inst);
    // Shader parameters setup
  }
  
  OnCreate() {
    // WebGL context available here
  }
  
  OnRender() {
    // Per-frame render logic
  }
};
```

#### Language Structure for Effects:
```json
{
  "text": {
    "effects": {        // NOT "behaviors"
      "myeffect": {
        "name": "My Effect",
        "description": "Visual effect description"
      }
    }
  }
}
```

### 🔧 PLUGIN ADDONS  
**Main Differences from Behavior:**

#### addon.json Changes:
```json
{
  "type": "plugin",
  "editor-scripts": ["plugin.js"],  // NOT behavior.js
  "file-list": [
    "aces.json", 
    "plugin.js",              // Main script name
    "icon.svg", 
    "lang/en-US.json", 
    "c3runtime/main.js"
  ]
}
```

#### plugin.js Structure:
```javascript
const PLUGIN_ID = "myPlugin";
const PLUGIN_CLASS = SDK.Plugins.myPlugin = class myPlugin extends SDK.IPluginBase {
  constructor() {
    super(PLUGIN_ID);
    this._info.SetName(lang(".name"));
    this._info.SetDescription(lang(".description"));
    this._info.SetC3RuntimeScripts(["c3runtime/main.js"]);
    
    // Plugin can be singleton or world
    this._info.SetIsSingleGlobal(true);  // For singleton plugins
    
    // Drawing surface (for drawable plugins)
    this._info.SetCanBeBundled(false);
    this._info.SetSupportsColor(true);
  }
};
```

#### c3runtime/main.js for Plugins:
```javascript
C3.Plugins.myPlugin = class myPlugin extends globalThis.ISDKPluginBase {
  constructor() { super(); }
};

C3.Plugins.myPlugin.Type = class myPluginType extends globalThis.ISDKPluginTypeBase {
  constructor(sdkPlugin, iObjectType) { super(sdkPlugin, iObjectType); }
};

C3.Plugins.myPlugin.Instance = class myPluginInstance extends globalThis.ISDKInstanceBase {
  constructor(inst) { 
    super(inst);
    // Plugin instance setup
  }
  
  OnCreate() {
    // Instance initialization
  }
  
  Tick() {
    // Per-frame logic
  }
  
  Draw(renderer) {
    // Drawing logic for drawable plugins
  }
};
```

#### Language Structure for Plugins:
```json
{
  "text": {
    "plugins": {        // NOT "behaviors"
      "myplugin": {
        "name": "My Plugin",
        "description": "Plugin functionality description"
      }
    }
  }
}
```

### 🎨 THEME ADDONS
**Completely Different Structure:**

#### addon.json for Themes:
```json
{
  "type": "theme",
  "id": "myTheme",
  "name": "My Theme",
  "version": "1.0.0.0",
  "author": "Your Name",
  "file-list": [
    "theme.css",
    "icon.svg",
    "lang/en-US.json"
  ]
}
```

#### NO JavaScript Files Required:
- No behavior.js, plugin.js, or effect.js
- No c3runtime/ folder needed  
- No aces.json needed
- Pure CSS-based theming

#### theme.css Structure:
```css
/* Main theme stylesheet */
.c3-toolbar {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.c3-panel {
  background: #2d3748;
  color: #e2e8f0;
}

/* Customize all UI elements */
.c3-button {
  background: #4a5568;
  border: 1px solid #718096;
}
```

#### Language Structure for Themes:
```json
{
  "text": {
    "themes": {         // NOT "behaviors"
      "mytheme": {
        "name": "My Theme",
        "description": "Custom UI theme"
      }
    }
  }
}
```

### 🎯 KEY DIFFERENCES SUMMARY:

| Aspect | Behavior | Effect | Plugin | Theme |
|--------|----------|--------|--------|-------|
| **Main Script** | behavior.js | effect.js | plugin.js | NONE |
| **Runtime Class** | C3.Behaviors.* | C3.Effects.* | C3.Plugins.* | NONE |
| **Base Class** | ISDKBehaviorBase | ISDKEffectBase | ISDKPluginBase | NONE |
| **Lang Section** | behaviors.* | effects.* | plugins.* | themes.* |
| **Has ACEs** | YES | YES | YES | NO |
| **Has Runtime** | YES | YES | YES | NO |
| **Main File** | JS Logic | Shader/Visual | Object Logic | CSS Only |

### ⚠️ CRITICAL POINTS FOR EACH TYPE:

#### Effects:
- Must handle WebGL shaders
- OnRender() instead of Tick()
- Shader parameter binding crucial
- Performance-critical (runs per pixel)

#### Plugins:
- Can be singleton or instanced
- May need drawing surface
- Complex ACE interaction patterns
- Object lifecycle management

#### Themes:
- No runtime code at all
- Pure CSS selectors
- Must respect C3 UI class structure
- Preview/testing different from others

---
Following this guide, you can develop successful addons in Construct 3 SDK v2.
When you get errors, check this list - 90% chance the solution is here!

Last update: September 2025
Compatible with Construct 3 r449.2+

